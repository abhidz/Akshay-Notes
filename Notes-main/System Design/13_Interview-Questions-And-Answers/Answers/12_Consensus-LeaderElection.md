# 12. Consensus and Leader Election: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 12)
Notes: [25_Consensus-And-Leader-Election](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md)

**Honest scope note:** this is a concept topic in the repo. You will not write Raft. The goal is to size a cluster, explain failure behaviour, and use leader election or locks correctly in application code. The repo has background services ([OnboardingParticipants Worker.cs](../../../../OnboardingParticipants/EC.OnboardingParticipants/EC.OnboardingParticipants/Worker.cs)) but no multi-instance singleton job or lock implementation, so code below is illustrative.

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

---

## 1. You run a scheduled job on 5 instances and it must run only once. How?

**Say it:**
"First I ask: what is the real requirement? Usually it is 'the effect must happen once', which I get by making the job idempotent, and 'it should run on one node' is only an optimisation. Then I choose the simplest mechanism. Best: do not run the schedule inside the app instances at all. Use a single scheduler, like a Kubernetes CronJob or Azure Functions timer, that triggers the work once. If the schedule must live in the app, use a library that coordinates through the database, like Hangfire or Quartz in clustered mode, where the job row is claimed with a database lock. Or I do my own lease: a row in SQL Server that one instance acquires with an atomic update and renews while it works. Whatever I choose, I assume two instances can still run it sometimes, for example after a pause, so the job body has idempotency keys and a unique constraint as the last line of defence."

**Why it's true:**
- A lease is a lock with an expiry, so a crashed holder does not block forever. Atomicity comes from one `UPDATE ... WHERE` statement.
- `sp_getapplock` is another option. It is tied to a session or transaction, so a dropped connection releases it. It needs a dedicated open connection while the job runs.
- Plain `lock` or `SemaphoreSlim` only works inside one process. It is useless across 5 instances.
- Clock skew: lease expiry compared with `SYSUTCDATETIME()` on the database server uses one clock, which avoids skew between app nodes.
- Leader election for the whole service (one active, others standby) is the same pattern with a longer lease and a renew loop.
- Fencing token (question 5): the lease row has a counter that increases on every acquire. Writes carry it.

```sql
CREATE TABLE dbo.JobLease (
  JobName      nvarchar(100) PRIMARY KEY,
  Owner        nvarchar(100) NULL,
  ExpiresAtUtc datetime2     NOT NULL,
  FencingToken bigint        NOT NULL DEFAULT 0
);

-- acquire: one atomic statement, only one instance gets rows affected = 1
UPDATE dbo.JobLease
SET Owner = @me, ExpiresAtUtc = DATEADD(second, 30, SYSUTCDATETIME()), FencingToken = FencingToken + 1
WHERE JobName = @job AND (ExpiresAtUtc < SYSUTCDATETIME() OR Owner = @me);
```

```csharp
public sealed class SingletonJob(IDbContextFactory<AppDb> factory) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));
        while (await timer.WaitForNextTickAsync(ct))
        {
            await using var db = await factory.CreateDbContextAsync(ct);
            var got = await db.Database.ExecuteSqlInterpolatedAsync($@"
                UPDATE JobLease SET Owner={Environment.MachineName},
                  ExpiresAtUtc=DATEADD(second,30,SYSUTCDATETIME()), FencingToken=FencingToken+1
                WHERE JobName='nightly-close' AND (ExpiresAtUtc < SYSUTCDATETIME() OR Owner={Environment.MachineName})", ct);
            if (got == 0) continue;               // someone else holds it
            await RunIdempotentWorkAsync(ct);     // renew the lease if the work is long
        }
    }
}
```

**More:** notes [Consensus and leader election, section 1 (leader election)](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md), [Inbox and idempotent consumers](../../07_Messaging/43_Inbox-And-Idempotent-Consumers.md), background services note: [11-Background-Jobs.md](../../../../OneNote-Notes/DotNet/11-Background-Jobs.md) (BackgroundService is a singleton per process, not per cluster). Code: [Worker.cs](../../../../OnboardingParticipants/EC.OnboardingParticipants/EC.OnboardingParticipants/Worker.cs) shows the single-process `BackgroundService` shape.

**Trap:** *"The lease holder is paused by a long GC and its lease expires. What now?"* → "Another instance takes over, then the first one wakes up and continues. So the job must be idempotent, and writes should carry the fencing token so the stale one is rejected."

---

## 2. How does a cluster pick a leader and what stops two leaders existing at once (split brain)?

**Say it:**
"It uses a majority vote. In Raft, nodes are followers by default and the leader sends heartbeats. If a follower hears nothing for a randomised timeout, around 150 to 300 ms, it becomes a candidate, increments the term, and asks for votes. Each node gives one vote per term, and a candidate wins only with a majority. Because two majorities of the same cluster always overlap in at least one node, and a node votes once per term, two leaders can never win the same term. If the old leader comes back, it sees a higher term and steps down. On top of that, a leader only confirms a write after a majority has stored it, so a leader cut off in a minority cannot commit anything. That is what stops split brain: you need the majority to do anything."

**Why it's true:**
- Majority quorum is `N/2 + 1`. Any two quorums intersect, so there is a node that knows about the latest decision.
- Random timeouts avoid split votes. If votes split, no one wins, and a new election starts with new random timeouts.
- Terms act as a logical clock. Any message with an older term is ignored.
- Real systems add a pre-vote phase so a node that was only briefly cut off does not disturb a healthy leader by incrementing terms. Verify in the specific implementation.
- Heartbeat and election timeouts are a trade-off: short means fast failover and more false elections from GC pauses or network blips, long means slow failover. Same as the CAP failure-detection point.
- Without consensus, 'leader' by simple ping and timeout is unsafe: a slow node is indistinguishable from a dead one.

**More:** note [Consensus, section 3 (Raft in plain words: roles, term, random timeout)](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md), [CAP section 5 (heartbeats and timeouts)](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md).

**Trap:** *"Can there ever be two leaders in Raft?"* → "At two different terms, briefly, yes: an old leader in a minority may not know it was replaced. But it cannot commit anything without a majority, so it is harmless, and it steps down when it sees the new term."

---

## 3. Why do clusters use odd numbers of nodes (3, 5)?

**Say it:**
"Because of quorum math. Quorum is half plus one, rounded down. Three nodes need 2 and tolerate 1 failure. Four nodes need 3 and still tolerate only 1 failure, so the fourth node adds cost and a bit more coordination but no extra fault tolerance. Five nodes need 3 and tolerate 2. The rule is that to survive F failures you need 2F+1 nodes. Odd numbers also make a clean split into majority and minority less ambiguous. With an even number, a network split can give a 2-2 tie where no side has a majority and the whole cluster stalls. In practice I use 3 for most things and 5 when I need to survive two failures, like a critical control plane across zones."

**Why it's true:**

| Nodes | Quorum | Failures tolerated |
| --- | --- | --- |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |
| 7 | 4 | 3 |

- More nodes is not always better. Every write waits for a majority, and a bigger cluster means more messages and a slower slowest-of-the-quorum. Consensus clusters are small on purpose, typically 3 or 5.
- Two data centers is a trap: with 3 nodes in DC A and 2 in DC B, losing A loses the quorum. Spread across three sites, or use a lightweight witness in a third location.
- Scaling reads and capacity is not done by adding consensus nodes. Use non-voting learners or replicas, or shard.
- SQL Server failover clusters count quorum votes including a witness, which serves as the odd tiebreaker.

**More:** note [Consensus, section 2 quorum table and "two data centers"](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md). Also [Multi data center, regional failover](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md).

**Trap:** *"Why not 2 nodes plus a tiebreaker script?"* → "A script that decides who is leader is itself a single point of failure and cannot distinguish a dead node from a partition. A witness node that votes is the same idea done correctly."

---

## 4. What happens to a Raft cluster during a network partition?

**Say it:**
"Say 5 nodes split into 3 and 2. The side with 3 has a majority. If the old leader is there, it keeps working. If it was on the other side, the 3-node side elects a new leader after the election timeout and continues to accept writes. The side with 2 cannot reach a quorum, so it cannot elect a leader and cannot commit writes. An old leader stuck on that side may accept requests but never gets a majority acknowledgement, so those writes are not committed and clients time out or get an error. When the partition heals, the old leader sees a higher term, steps down, and its uncommitted entries are overwritten by the new leader's log. So no committed data is lost and there are never two committed histories. The price is that the minority side is unavailable. That is the C in CAP: Raft chooses consistency over availability."

**Why it's true:**
- Committed means replicated on a majority. Any future leader must have all committed entries, because winning requires votes from a majority, and voters grant votes only to candidates whose log is at least as up to date.
- Reads need care. Reading from a follower or an old leader can return stale data. Linearizable reads go through the leader with a lease or a read-index check. etcd offers both linearizable and serializable (stale) reads.
- Clients should retry against another node with a timeout, and operations should be idempotent, because a timeout does not tell you whether the write committed.
- If 3 of 5 nodes are down, the cluster is unavailable but consistent. Surviving nodes cannot elect themselves. This is the intended behaviour.
- Kubernetes example: if etcd loses quorum, the API server stops accepting changes, but running pods keep running.

```csharp
// Client of a CP store: bounded timeout, retry, idempotent request id
var req = new PutRequest { Key = key, Value = value, RequestId = Guid.NewGuid().ToString() };
var resp = await client.PutAsync(req, deadline: DateTime.UtcNow.AddSeconds(2), cancellationToken: ct);
```

**More:** notes [Consensus, sections 2 and 3 (3 vs 2 split, log replication)](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md), [CAP, CP vs AP table](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md), [Timeouts](../../08_HTTP-Resilience/30_Timeouts.md), [Idempotency and safe retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md).

**Trap:** *"Can the minority side serve reads?"* → "Only possibly stale ones. If I need linearizable reads, no. Some systems let you opt into stale follower reads, which is an AP-style trade-off for that one query."

---

## 5. 🧠 A distributed lock with Redis: what can go wrong and what are fencing tokens?

**Say it:**
"A basic Redis lock is `SET key value NX PX 30000`: set only if absent, with an expiry, and release only if the value still matches, using a Lua script. It works for efficiency locks, like avoiding duplicate work. It is not safe for correctness, for three reasons. One, the expiry: if the holder pauses for a GC, a slow network call or a CPU stall longer than the TTL, the lock expires, a second client takes it, and now two clients both believe they hold it. Two, failover: with async replication, the master can die before the lock key reaches the replica, so the new master grants the same lock again. Three, clock and timing assumptions, which is the heart of the Redlock debate. The fix for correctness is a fencing token. Each time the lock is granted, it comes with a number that only grows. The protected resource, like the database, remembers the highest token it has seen and rejects any write with a lower one. So a stale holder that wakes up late is refused. If I need real correctness, I use a system built on consensus, like etcd, ZooKeeper or a database transaction, and a fencing token."

**Why it's true:**
- Martin Kleppmann's critique of Redlock: it relies on bounded delays and clocks, which real systems do not guarantee. Salvatore Sanfilippo (antirez) disagreed. The safe summary is: Redlock is fine as an efficiency lock, and for correctness use fencing or a real consensus store. State this as a known debate, not a verdict.
- Always release with compare-and-delete (Lua), otherwise a slow client can delete a lock now owned by someone else.
- Lock renewal (watchdog) helps for long jobs, but renewal itself can be paused. It does not remove the need for fencing.
- Redis does not produce fencing tokens by itself with `SET NX`. You can `INCR` a counter at acquire time, but that must be atomic with the acquire (in one Lua script).
- Often the best lock is the database you are already writing to: optimistic concurrency with a `rowversion`, or `UPDATE ... WHERE Version = @v`, needs no external lock at all.
- Operational: lock TTL should be tuned from measured job duration percentiles. Alert on lock acquisition failures and long hold times.

```csharp
// Efficiency lock with StackExchange.Redis (not a correctness guarantee)
var token = Guid.NewGuid().ToString();
if (await db.LockTakeAsync("lock:close-month", token, TimeSpan.FromSeconds(30)))
{
    try { await DoWorkAsync(ct); }
    finally { await db.LockReleaseAsync("lock:close-month", token); } // compare-and-delete inside
}
```

```sql
-- Correctness: the resource enforces the fencing token
UPDATE dbo.Reports
SET Data = @data, LastFence = @fence
WHERE Id = @id AND LastFence < @fence;       -- stale holder (smaller token) updates 0 rows
```

**More:** notes [Consensus (leader election and split brain)](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md), [Rowversion concurrency (lock-free alternative)](../../02_Database/5_Concurrency-Rowversion.md), [Redis cache stampede (lock use in caching)](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md), [Redis basics](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md).

**Trap:** *"So never use Redis locks?"* → "Use them where a double run is harmless or cheap to detect, like cache refresh. Where a double run corrupts data, put the guard in the resource with a fencing token or a constraint."

---

## 6. Where do you rely on consensus in your stack without writing it yourself?

**Say it:**
"Quite a few places, and knowing them helps me size and operate them. Kubernetes keeps all cluster state in etcd, which runs Raft, usually on 3 or 5 control plane nodes. Kafka uses a controller quorum, KRaft in newer versions or ZooKeeper before, to elect partition leaders and track metadata. Redis Sentinel runs a quorum of sentinels to agree that the primary is down and to promote a replica. SQL Server Availability Groups sit on Windows Server Failover Clustering, which uses quorum with a witness to decide who is primary. Service discovery and config tools like Consul and etcd use Raft. Cloud databases like Cosmos DB or Azure SQL hide it, but replication inside uses quorum protocols. What I do in application code is use these, for example a lease or leader election library on top of Kubernetes or a database, not build my own."

**Why it's true:**
- Sizing: 3 or 5 nodes, spread over failure domains (zones), fast disks for the log (etcd is sensitive to disk fsync latency), and low-latency links between nodes.
- Operating: watch for leader changes, which signal instability. Frequent elections usually mean network or disk latency problems.
- Kubernetes: leader election for controllers uses a `Lease` object in the API (built on etcd). The .NET Kubernetes client has leader election helpers. Verify the exact package for your version.
- RabbitMQ quorum queues use Raft for replicated queues, and are the recommended replicated queue type in current versions (verify for your version). Classic mirrored queues were deprecated.
- Managed services shift the work but not the limits: the 3-node quorum still applies, and a zone loss still triggers failover.

| Tool | Agrees on | Typical size |
| --- | --- | --- |
| Kubernetes (etcd) | Cluster state | 3 or 5 |
| Kafka (KRaft or ZooKeeper) | Controller, partition leaders | 3 or 5 controllers |
| Redis Sentinel | New primary | at least 3 sentinels |
| SQL Server AG (WSFC) | Primary replica | nodes plus witness |
| RabbitMQ quorum queues | Queue replication | 3 replicas typical |

**More:** notes [Consensus, section 4 (where it shows up)](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md), [Kafka basics](../../07_Messaging/23_Kafka-Basics.md), [MassTransit RabbitMQ topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md).

**Trap:** *"Your app is stateless. Where does it touch consensus?"* → "Indirectly, every time it uses the database primary, the broker, or leader-elected jobs. The stateless part is easy because the stateful parts already did the hard work for it."

---

### Quick recall
Singleton job: make the work idempotent, then use one scheduler (CronJob), a clustered library, or a SQL lease with a fencing counter. Leader election: majority vote, one vote per term, higher term wins, writes need a majority. Odd sizes because 4 tolerates the same as 3; survive F failures with 2F+1. Partition: majority side continues, minority stops, old leader steps down and loses uncommitted writes. Redis lock: fine for efficiency, unsafe for correctness (TTL expiry, failover, pauses); fix with fencing tokens checked by the resource or use a consensus store or DB constraint. You rely on consensus in etcd, Kafka, Sentinel, SQL Server AG, RabbitMQ quorum queues.

Next: Topic 13, Authentication and Authorization (OAuth2, OIDC, JWT).
