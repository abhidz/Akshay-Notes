# 11. Multi Data Center and CAP: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 11)
Notes: [17_Multi-Data-Center](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [19_CAP-Theorem](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md)

**Honest scope note:** multi-region and CAP are concept notes in this repo, not built. The answers are the technically correct ones, phrased as "how I would design it". Do not claim you ran an active-active setup unless you did.

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

---

## 1. 🔥 Explain CAP with a real decision you made or would make. Do not recite the triangle.

**Say it:**
"Take a case management system with replicated data. During a network partition, a node that cannot reach the others must choose: answer with possibly stale data, or refuse. That choice is per feature, not per product. For a payment or for 'is this seat or this last unit of stock still free', I choose consistency. I would rather return an error or ask the user to retry than double-sell or double-charge. For a dashboard counter, a product listing, or 'last seen', I choose availability, because a number that is a few seconds old costs nothing and an error page costs a sale. So I go feature by feature and ask: if this data is wrong for a few seconds, does the business get hurt? If yes, CP. If no, AP, and I get better uptime and latency. I also remember that partition tolerance is not optional. Any system with more than one node over a network will see partitions, so the real choice is C or A during that partition."

**Why it's true:**
- CAP only applies to the data layer: nodes holding replicated state that must agree. Stateless API instances behind a load balancer are not a CAP scenario.
- A single node has no partitions between nodes, so CAP does not apply.
- Many systems expose it as a knob: SQL Server Always On sync vs async commit, Cassandra `QUORUM` vs `ONE`, MongoDB `w:"majority"`, DynamoDB `ConsistentRead`, Kafka `acks=all` with `min.insync.replicas`.
- AP-designed systems are stale all the time, not only during a partition, because waiting for cross-node agreement on every write is slow. That is the PACELC point (question 7).
- Idempotency and client-side caching are not CAP topics. People wrongly drag CAP into any trade-off.

```csharp
// Same product, two decisions
// CP-style: stock decrement is conditional and atomic in one SQL Server primary.
var rows = await db.Database.ExecuteSqlInterpolatedAsync($@"
    UPDATE Inventory SET Qty = Qty - {qty}
    WHERE ProductId = {id} AND Qty >= {qty}", ct);
if (rows == 0) return Results.Conflict("Out of stock");   // refuse rather than oversell

// AP-style: catalog read from cache or replica, stale is acceptable
var product = await cache.GetOrCreateAsync($"product:{id}", _ => repo.GetAsync(id, ct));
```

**More:** note [CAP, sections 1, 3, 6 and 7 (decide per feature, CP vs AP examples)](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md), [Database replication, sync modes](../../02_Database/4_Database-Replication.md). Concurrency-safe decrement relates to [rowversion concurrency](../../02_Database/5_Concurrency-Rowversion.md).

**Trap:** *"So SQL Server is CA?"* → "No. CA means no partition tolerance, which is not a real option for a distributed system. The question is what it does when a partition happens, and that depends on its configuration."

---

## 2. Active-passive vs active-active across regions: what makes active-active hard?

**Say it:**
"Active-passive means one region serves all traffic and a second region has replicated data on standby. It is simpler and cheaper to reason about. The downsides: the standby capacity is mostly idle, failover takes minutes, and with async replication you can lose the last few seconds of writes. Active-active means both regions serve real traffic and writes. You get lower latency for nearby users and no idle region. What makes it hard is the data. If two regions can both write the same record, you can get conflicting writes, and cross-region latency of around 100 to 200 ms means you cannot do a synchronous quorum on every write without making everything slow. So you need a conflict strategy, idempotent writes, replication lag handling, and global uniqueness for things like IDs and usernames. Most teams should go active-passive, or active-active only for data that can be partitioned by region, for example users with a home region."

**Why it's true:**
- Easiest 'active-active' is really 'each user or tenant has a home region and writes go there'. Other regions can read local replicas. That avoids write conflicts.
- True multi-writer needs conflict resolution, see question 5.
- Global uniqueness (email, order numbers) either needs a single owner region or ID schemes with region prefix.
- Cross-region latency is physics. Same-region sync replication costs about 1 ms or less, cross-continent costs 100+ ms per commit, which is why cross-region is nearly always asynchronous.
- Operational cost: you must test failover regularly, or it will not work when needed. Game days.
- Capacity: in active-active, each region must be able to carry the other's load during failover, so you cannot run both at 80%.

| | Active-passive | Active-active |
|---|---|---|
| Writes | One region | Both (or home-region) |
| Failover | Promote standby, minutes | Reroute traffic, seconds |
| Data risk | Lose lag window (RPO) | Conflicts and duplicates |
| Cost and complexity | Lower | High |

**More:** note [Multi data center, two realistic patterns and the trade-off](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [Database replication](../../02_Database/4_Database-Replication.md).

**Trap:** *"Why not just run active-active, then you have no failover?"* → "Because I would trade a simple failover problem for a permanent conflict-resolution problem. I only accept that if latency or availability requirements force it."

---

## 3. Define RPO and RTO. What numbers would you target for a payments system and what does it cost?

**Say it:**
"RPO, recovery point objective, is how much data I can afford to lose, measured in time. RTO, recovery time objective, is how long I can be down. For a payments system, inside one region I want RPO zero: synchronous commit to a second node in another availability zone, so a committed payment is on two machines before I acknowledge it. Across regions, I accept a small RPO, seconds, because synchronous cross-region commit adds 100+ ms to every payment. For RTO, I would target minutes for a regional disaster, and automatic failover within a region in under a minute or so. The cost: RPO zero means synchronous replication, which adds commit latency and can block writes if the secondary is unreachable. Low RTO means a warm standby that is always running, which is double the infrastructure, plus regular failover drills. So I take the targets from the business: what does one hour of downtime or one lost transaction cost?"

**Why it's true:**
- Choose targets per tier, not for the whole system. Payments and ledger: RPO near 0. Search index or analytics: hours are fine, they can be rebuilt.
- Backups cover a different failure: human error or corruption. Replication copies the bad delete too. Need point-in-time restore on top of replicas.
- Reconciliation is the safety net for the RPO gap. With async cross-region, compare with the payment gateway's records after failover to find payments that were charged but not in your database. Idempotency keys make replays safe.
- Azure SQL failover groups and geo-replication are async across regions, and Microsoft documents a small RPO and an RTO of the order of seconds to a minute for the geo-failover process. Treat exact figures as 'verify against current Azure docs'.
- The RTO you can promise is what you have actually tested, not what the diagram says.

```sql
-- SQL Server Always On: sync commit inside the region, async to the DR region
ALTER AVAILABILITY GROUP [AG_Payments] MODIFY REPLICA ON N'SQL-AZ2'
  WITH (AVAILABILITY_MODE = SYNCHRONOUS_COMMIT, FAILOVER_MODE = AUTOMATIC);
ALTER AVAILABILITY GROUP [AG_Payments] MODIFY REPLICA ON N'SQL-DR1'
  WITH (AVAILABILITY_MODE = ASYNCHRONOUS_COMMIT, FAILOVER_MODE = MANUAL);
```

**More:** notes [Database replication, section 4 (sync vs async and lag)](../../02_Database/4_Database-Replication.md), [Multi data center, why companies do it](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [SLO, SLI and alerting](../../09_Observability/26_SLO-SLI-And-Alerting.md) for turning targets into measurable numbers. Replication lag is the thing to alert on.

**Trap:** *"Can you get RPO zero across regions?"* → "Only with synchronous commit across regions, paying that round trip on every write and risking write unavailability when the link is down. Most teams accept a small RPO and reconcile."

---

## 4. A region goes down. What happens to users and data, step by step?

**Say it:**
"Step one, detection. Health checks from outside the region, not from inside it, fail, and an alert fires. Step two, a decision: automatic or a human declares failover. For databases I usually require a human or a strict automated rule, because a false failover is worse than a short outage. Step three, promote the standby database in the surviving region. With async replication, whatever had not replicated yet is the RPO loss. Step four, shift traffic: DNS with a low TTL, or a global load balancer like Front Door or Traffic Manager, stops sending users to the dead region. Step five, the app tier in the surviving region scales up, caches are cold so expect extra DB load, queues are drained or replayed. Users see errors and slowness for the RTO window, and a few of the most recent writes may be missing. Afterwards, I reconcile, then rebuild the old region as the new standby. I never let the old primary come back and accept writes on its own, because that is split brain."

**Why it's true:**
- Fencing the old primary is critical: when it recovers, it must be forced read-only or reseeded from the new primary.
- DNS failover is limited by client and resolver TTL caching. A global load balancer with health probes reacts faster.
- Cold caches plus a retry storm can overload the surviving region. Use rate limiting, load shedding, circuit breakers, and jittered retries. That is the HTTP resilience toolkit.
- Messages in flight: with the outbox pattern and idempotent consumers, replays after failover are safe. Without them you get duplicates or loss.
- Config and secrets must already exist in the DR region. Infrastructure as code and regular drills.

```csharp
// Retries must back off with jitter, or the failover causes a thundering herd
builder.Services.AddHttpClient("orders").AddResilienceHandler("default", b =>
{
    b.AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 3, BackoffType = DelayBackoffType.Exponential, UseJitter = true });
    b.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions());
});
```

**More:** notes [Multi data center](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [Backoff and jitter](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md), [Circuit breaker](../../08_HTTP-Resilience/34_Circuit-Breaker.md), [Load shedding and 429](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [Outbox pattern](../../07_Messaging/2_Outbox-Pattern.md). Code in repo: [ResiliencePoc](../../../../ResiliencePoc) (resilience pipeline demos).

**Trap:** *"Why not fail over automatically for everything?"* → "Because partitions look like outages. If the link between regions breaks, both sides can think the other is dead. Automatic failover needs a quorum or witness in a third location."

---

## 5. How do you resolve conflicting writes from two regions?

**Say it:**
"First I try to avoid conflicts by design: give each record a single owner region, so only one region writes it. That is the best fix. If both regions must write the same record, I pick a strategy per data type. Last write wins using a timestamp is simple but silently loses one update, and clocks drift, so it is only ok for low-value data. Version vectors or logical clocks detect a real conflict so I can merge or ask the user. For things like counters, sets and carts, CRDTs merge automatically without losing updates. For business data like case status, I use rules: a state machine where some transitions win over others, or a manual review queue. In all cases writes must be idempotent, each region uses unique ID ranges, and I monitor the conflict rate, because a rising conflict rate is a design smell."

**Why it's true:**
- LWW needs a trustworthy clock. Hybrid logical clocks reduce, but do not remove, the risk.
- Amazon's original cart merged by taking the union of items, accepting that a deleted item might reappear.
- Cosmos DB multi-region write defaults to last-writer-wins on a timestamp property, with custom merge procedures as an option (verify against current docs).
- SQL Server peer-to-peer or merge replication can do multi-writer, with conflict detection, but they are heavy and rarely the first choice today.
- Money must not be conflict-merged. Keep money on a single-writer ledger.

```csharp
// Optimistic concurrency with rowversion: detect, do not silently overwrite
try { await db.SaveChangesAsync(ct); }
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync(ct);
    // domain rule: merge fields, or return 409 so the caller re-reads and retries
}
```

**More:** notes [Multi data center (active-active needs conflict handling)](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [CAP section 7 (cart merge example)](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md), [Rowversion concurrency](../../02_Database/5_Concurrency-Rowversion.md).

**Trap:** *"Why not last write wins everywhere?"* → "It is data loss by design. A customer's address update can be thrown away by a stale write from another region. I only accept it where losing an update is harmless."

---

## 6. Is a single-region SQL Server with an Always On group CP or AP? Explain.

**Say it:**
"It depends on the configuration, and that is the point. With synchronous commit and automatic failover, it leans CP. The primary does not acknowledge a commit until a secondary has hardened the log, so there is no data loss on failover, and a failover only happens with cluster quorum, otherwise nothing is promoted. If the cluster loses quorum, the database goes offline rather than risk two primaries. With asynchronous commit, it leans AP: the primary keeps acknowledging writes while the secondary lags, and a failover can lose data. Reads from a readable secondary are eventually consistent and can be stale. One nuance people miss: if a sync secondary becomes disconnected, the primary can keep committing after a timeout, so unless I set the required synchronized secondaries setting, 'synchronous' can quietly degrade to availability-first."

**Why it's true:**
- Always On sits on Windows Server Failover Clustering (or Pacemaker on Linux). Quorum comes from a majority of votes: nodes plus a witness (file share, cloud witness). That is consensus. See the consensus answers.
- `REQUIRED_SYNCHRONIZED_SECONDARIES_TO_COMMIT` (SQL Server 2017 and later) makes the primary stop committing if not enough sync secondaries are connected. This trades availability for consistency, a CAP knob. Verify version support.
- The default session timeout between replicas is about 10 seconds. Verify for your version. That is the failure-detection delay and it is itself a trade-off, as in the CAP note on timeouts.
- Applications reading from a readable secondary see data lagging behind the primary. The `ApplicationIntent=ReadOnly` connection option routes them there.

```csharp
// Reads that can tolerate lag go to the readable secondary
var readOnlyConn = "Server=tcp:ag-listener,1433;Database=Cases;ApplicationIntent=ReadOnly;MultiSubnetFailover=True;...";
services.AddDbContext<ReadDbContext>(o => o.UseSqlServer(readOnlyConn));
```

```sql
ALTER AVAILABILITY GROUP [AG1] SET (REQUIRED_SYNCHRONIZED_SECONDARIES_TO_COMMIT = 1);
```

**More:** notes [CAP, section 6 config knobs table (SQL Server Always On row) and section 5 (how a partition is detected)](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md), [Database replication](../../02_Database/4_Database-Replication.md), [Consensus and leader election, quorum table](../../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md).

**Trap:** *"Single region, so no partition, so CAP does not apply?"* → "Partitions can still happen between nodes in the same region, like a switch or a firewall problem. The nodes are multiple, the network is real, so the choice still exists."

---

## 7. 🧠 CAP says pick two. Why is that misleading in practice? (PACELC)

**Say it:**
"There are three reasons. One, partition tolerance is not a feature you pick, it is a fact of networks, so the real choice is only consistency or availability during a partition. 'CA' is not a real option for a distributed system. Two, it is not a one-time choice for the whole system. Each feature, even each operation, can choose differently, and many systems have tunable consistency. Three, CAP only talks about the rare case of a partition, but the trade-off you live with every day is different: PACELC. If there is a Partition, choose Availability or Consistency. Else, when everything is fine, choose Latency or Consistency. Even with a healthy network, waiting for replicas to confirm costs latency. That is why Dynamo-style systems are stale all the time, and why a system can be 'CP' in CAP terms but still be low-latency by being PA/EL or PC/EC. In interviews I use PACELC, because latency vs consistency is the daily decision."

**Why it's true:**
- Examples of PACELC classification (commonly cited, verify per version and config): DynamoDB and Cassandra default PA/EL. A strongly consistent single-leader store like a sync-replicated SQL database is PC/EC. MongoDB defaults are often described as PA/EC, with variations by write concern.
- Consistency in CAP means linearizability. It is different from the C in ACID, which is about constraints. Mixing these up is a classic interview mistake.
- Availability in CAP means every non-failing node answers, a strict definition. 'Five nines' is different.
- Consistency is a spectrum: linearizable, sequential, causal, read-your-writes, monotonic reads, eventual. Often I only need read-your-writes: route the user's reads to the primary for a few seconds after their write.

```csharp
// Read-your-writes without full consistency: pin recent writers to the primary
var readFromPrimary = ctx.User.HasRecentWrite(TimeSpan.FromSeconds(5));
var db = readFromPrimary ? primaryFactory.Create() : replicaFactory.Create();
```

**More:** notes [CAP, section 3 (why "pick any 2" is misleading), section 8 (apps are AP by design, not only during a partition)](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md), [Database replication, lag](../../02_Database/4_Database-Replication.md). The PACELC term itself is not in the note, add it there.

**Trap:** *"Is C in CAP the same as C in ACID?"* → "No. CAP's C is linearizability: all nodes show the latest write. ACID's C is about the database moving between valid states under its constraints."

---

## 8. Data residency rules say EU data must stay in the EU. How does that change your architecture?

**Say it:**
"It turns the region into part of the data model. Every tenant or user gets a home region, and personal data is stored and processed only there. I deploy the stack as independent regional cells: each has its own database, cache, queue, blob storage and backups. A thin global layer routes a request to the right cell, and that global layer holds only non-personal routing data, such as tenant ID to region. Active-active across the EU and US is then simple, since tenants do not share data, and failover for EU data goes to another EU region only. I also check the less obvious places where personal data leaks: logs and traces, analytics pipelines, search indexes, backups, support tooling, third-party processors, and a CDN. Cross-region reports use anonymised or aggregated data. And I involve legal early, because the real rule depends on the regulation and the contract."

**Why it's true:**
- Sharding by region: this is the 'geographic and compliance' reason for sharding in the sharding note. The shard key is tenant, mapped to a region.
- Identity: the login or token issuer is a classic problem. A user's email lookup must not need a global database of personal data. Options: regional identity providers, or a global directory with only a hash.
- Disaster recovery inside the boundary: two EU regions, never an EU primary with a US standby.
- Operations: engineers' access to production data from outside the region may itself count as a transfer. Use access controls and audit.
- Multi-tenancy in EF Core: with database per tenant or region, resolve the connection string by tenant at request time.

```csharp
// Resolve the regional cell from the tenant, never from the caller's location
public sealed class RegionRouter(ITenantDirectory dir)
{
    public async Task<Cell> CellForAsync(Guid tenantId, CancellationToken ct)
    {
        var region = await dir.GetHomeRegionAsync(tenantId, ct);   // "eu-west", "us-east"
        return Cells.For(region);                                  // connection strings, queue, blob account
    }
}
```

**More:** notes [Sharding, section 1 (geographic and compliance requirement)](../../02_Database/16_Database-Sharding.md), [Multi-tenancy, database-per-tenant model](../../02_Database/15_Multi-Tenancy.md), [Multi data center, compliance reason](../../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [Logging](../../09_Observability/7_Logging.md) (what you log can be personal data).

**Trap:** *"Can you still do a global user search?"* → "Not over personal data. I either search per region and merge, or keep a global index of non-personal identifiers that points to the home region."

---

### Quick recall
CAP is a per-feature choice during a partition: money, seats, stock are CP; counts, catalog, last-seen are AP. P is not optional. Active-passive is simple, active-active needs conflict handling or home-region ownership. RPO is data loss in time, RTO is downtime; payments: RPO zero in-region with sync commit, small RPO across regions, reconcile after. Region failover: detect from outside, promote standby, shift traffic, fence the old primary, warm caches carefully. Conflicts: avoid by single owner, else LWW only for low value, vectors or CRDTs or rules. Always On is CP-leaning with sync commit and quorum, AP-leaning with async. PACELC adds latency vs consistency when there is no partition. Residency: regional cells, home region per tenant, watch logs, backups, search and support access.

Next: Topic 12, Consensus and Leader Election.
