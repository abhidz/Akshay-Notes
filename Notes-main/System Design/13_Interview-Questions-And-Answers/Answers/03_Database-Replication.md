# 03. Database Replication: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 3)
Notes: [4_Database-Replication](../../02_Database/4_Database-Replication.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** your own notes and code that show the idea.

**Honest scope.** Your note says replication is a concept note and is **not implemented** in the repo. Your code does have the seam that makes it easy: `ICaseReadService` / `CaseReadService`, which is the only class that decides where reads come from. So say: "In my demo reads go through one read service on the same DB, so pointing it at a replica is a one-class change." Do not say you run replicas unless you really have.

SQL Server vocabulary used below: Always On availability groups (primary and secondary replicas), synchronous-commit vs asynchronous-commit, readable secondary, `ApplicationIntent=ReadOnly`. On Azure SQL the names differ (geo-replication, read scale-out, zone redundancy). Check your platform edition, because readable secondaries need the right edition or tier (verify).

---

## 1. 🔥 A user updates their profile and the next page load shows the old data. You use read replicas. Explain and fix.

**Say it:**
"This is replication lag. The write committed on the primary, and the next read went to a replica that has not replayed that log record yet. So the user sees old data, and thinks the save failed. The fix is read-your-writes consistency, and there are three options. First, avoid the second read: return the updated object in the POST or PUT response and let the UI use it. Second, for a short window after a write, route that user's reads to the primary, say 5 to 10 seconds, tracked in a cookie or a claim with a timestamp. Third, for reads that must be correct, always use the primary. I do not use the replica for anything where the user just wrote and expects to see it. And I monitor replica lag so I know how long that window must be."

**Why it's true:**
- Async replication ships the log and the replica replays it. Normal lag is milliseconds, but it is unbounded under load.
- Sticky-to-primary after write is cheap and works well. Cost: a bit more primary load right after writes.
- Strictest version: carry a "min required position" with the user and only read from a replica that has reached it. SQL Server has no neat built-in token for this at the app level, so the time window is the practical choice.
- Monotonic reads is the other symptom: the user refreshes twice and the second page is older than the first, because the two reads hit two replicas with different lag. Fix by keeping one user on one replica for a session.

```csharp
// Write path: return the new state, mark the user as "recently wrote"
[HttpPut("profile")]
public async Task<ActionResult<ProfileDto>> Update(UpdateProfile cmd, CancellationToken ct)
{
    var dto = await _mediator.Send(cmd, ct);                       // writes to the primary
    Response.Cookies.Append("primary-until",
        DateTimeOffset.UtcNow.AddSeconds(10).ToUnixTimeSeconds().ToString(),
        new CookieOptions { HttpOnly = true, SameSite = SameSiteMode.Strict });
    return dto;                                                    // UI uses this, no re-read
}

// Read side: choose the context
bool usePrimary = long.TryParse(Request.Cookies["primary-until"], out var until)
                  && until > DateTimeOffset.UtcNow.ToUnixTimeSeconds();
```

**Trap:** *"Just make replication synchronous then?"* → "That removes lag but slows every write and a replica outage can block writes. I fix it at the read path, which is cheaper."

**More:** [4_Database-Replication.md, sections 4 (lag) and 6 (what the developer owns)](../../02_Database/4_Database-Replication.md) · [CaseReadService.cs (the single read seam)](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) · [ICaseReadService.cs](../../../../CoreApplication/EC.Application/Case/Get/ICaseReadService.cs) · [6_CQRS.md, section 4 (levels of CQRS)](../../10_Architecture-And-Distributed-Theory/6_CQRS.md)

---

## 2. How do you decide which queries are allowed to go to a replica?

**Say it:**
"I ask one question: what happens if this answer is a few seconds old? If the answer is 'nothing', it can go to a replica. Dashboards, reports, search pages, list screens, exports, anything for analytics. If the answer is 'someone makes a wrong decision or loses money', it stays on the primary. That means: a read right after the same user's write, a read that feeds a validation, balance or stock checks, anything inside a write transaction, and uniqueness checks. I make it explicit in the code, not automatic. Reads go through a read-only path, and the default for anything not marked is the primary, because stale data is a quiet bug while extra primary load is a visible one."

**Why it's true:**
- A read inside a write flow ("load, check, then update") must be on the primary. Using a replica there causes lost updates and double spends.
- Opt-in beats opt-out. New code is safe by default.
- With CQRS this maps naturally: queries use a read service, commands use the write context. Your repo already splits them.
- A heavy report on a replica still costs the replica. Offloading does not mean free. A long query on a readable secondary can also delay log replay and increase lag (verify behaviour for your SQL Server version).

```csharp
// Read context: separate connection string with read intent, no tracking
services.AddDbContext<EcReadDbContext>(o =>
    o.UseSqlServer(readConnString)   // "...;ApplicationIntent=ReadOnly;"
     .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
```

**Trap:** *"How do you stop a developer from writing through the read context?"* → "The replica rejects writes, so it fails loudly in test. I also expose only `IQueryable` reads from the read context, with no `SaveChanges` exposed."

**More:** [4_Database-Replication.md, section 6](../../02_Database/4_Database-Replication.md) · [6_CQRS.md, sections 2 and 4](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [CaseReadService.cs (AsNoTracking + Select projection)](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) · [GetCaseByIdQueryHandler.cs (query only calls the read service)](../../../../CoreApplication/EC.Application/Case/Get/GetCaseByIdQueryHandler.cs)

---

## 3. Replica lag is 30 seconds during a batch job. What breaks in your system and how do you protect it?

**Say it:**
"Anything that assumes reads are fresh breaks. Users do not see their own changes, a workflow reads old status and takes the wrong branch, dashboards show wrong totals, and a consumer that reads the replica after getting an event can find nothing yet and fail. To protect the system: first, detect lag. I monitor it and alert on it, in SQL Server through the availability group dashboards and DMVs such as `sys.dm_hadr_database_replica_states`. Second, make the app lag-aware: if lag is above a threshold, route reads to the primary, or show a 'data may be delayed' hint. Third, fix the cause: the batch job writes huge transactions, so I break it into small batches with pauses, run it off-peak, and avoid giant single transactions that make the replica replay one long unit. Fourth, event consumers should retry on not-found for a short time, or read from the primary."

**Why it's true:**
- Lag comes from log volume the replica cannot replay fast enough, or from a single huge transaction, or from blocked redo because of long read queries on the replica.
- Useful measures: log send queue size, redo queue size, redo rate, and a timestamp heartbeat table you update every second on the primary and compare on the replica. The heartbeat gives lag in seconds, which is what the app cares about.
- Circuit-breaker idea for reads: "if lag > N seconds, fall back to primary", with a ceiling so the primary does not melt.
- Batching with `ExecuteUpdate` in chunks of a few thousand rows keeps each transaction short and lag smooth.

```csharp
// Batch in small chunks so the replica can keep up
int affected;
do
{
    affected = await db.Orders
        .Where(o => o.Status == Status.Stale)
        .Take(5000)                           // verify: use a keyed batch for stable paging
        .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, Status.Archived), ct);
    await Task.Delay(200, ct);                // breathing room for replication
} while (affected > 0);
```

```sql
-- Heartbeat: primary writes, app compares on replica
UPDATE dbo.Heartbeat SET Utc = SYSUTCDATETIME() WHERE Id = 1;
-- On replica: SELECT DATEDIFF(SECOND, Utc, SYSUTCDATETIME()) AS LagSeconds FROM dbo.Heartbeat;
```

**Trap:** *"Why not stop reads from replicas completely while lag is high?"* → "Then the primary takes all the read load, possibly during a batch job, and could fall over. I degrade in steps: route critical reads to primary, keep cheap reports on the replica or pause them."

**More:** [4_Database-Replication.md, section 4 (sync modes and lag)](../../02_Database/4_Database-Replication.md) · [7_Pagination-Offset-vs-Keyset.md](../../02_Database/7_Pagination-Offset-vs-Keyset.md) (keyed batching idea) · [Observability notes folder](../../09_Observability/) for the metric and alert side

---

## 4. Sync vs async replication: what are you trading, and which would you pick for payments?

**Say it:**
"I am trading write latency and availability against data loss. Asynchronous: the primary commits and moves on, the replica catches up later. Writes are fast, but if the primary dies suddenly, the last few transactions that were not yet shipped are lost. That is a non-zero RPO. Synchronous: the primary waits until the replica has hardened the log before it tells the client 'committed'. No acknowledged transaction is lost, RPO is zero, but every write pays a network round trip, and if the replica is unreachable, writes can stall or the system has to drop to async. For payments I want zero loss of acknowledged transactions, so I use synchronous commit to a nearby standby in the same region or zone, and async to far-away replicas for read scale and disaster recovery. Lose a payment record and you have a reconciliation and trust problem."

**Why it's true:**
- In SQL Server Always On, synchronous-commit is what allows automatic failover without data loss. Async-commit replicas support manual forced failover with possible data loss.
- Sync cost is the round-trip latency between nodes, so keep the sync partner close (same region, different zone). Sync across continents makes every commit slow.
- Honest nuance: even with sync, you protect "acknowledged" commits. A client that timed out may not know if its payment committed. That is why payments also need idempotency keys.
- Typical pattern: one sync standby for HA, N async replicas for reads and DR.
- Money-moving code should also not read balances from an async replica.

```sql
-- SQL Server availability group: per-replica commit mode (illustrative)
ALTER AVAILABILITY GROUP [AG1]
MODIFY REPLICA ON N'SQLNODE2' WITH (AVAILABILITY_MODE = SYNCHRONOUS_COMMIT, FAILOVER_MODE = AUTOMATIC);
ALTER AVAILABILITY GROUP [AG1]
MODIFY REPLICA ON N'SQLNODE3' WITH (AVAILABILITY_MODE = ASYNCHRONOUS_COMMIT, FAILOVER_MODE = MANUAL);
```

**Trap:** *"Sync replica goes down. Do payments stop?"* → "In SQL Server the primary can keep running and the replica goes out of sync, with a durability gap until it returns. Whether to block instead is a business decision. For payments some teams prefer to stop rather than run unprotected."

**More:** [4_Database-Replication.md, section 4 (sync modes)](../../02_Database/4_Database-Replication.md) · [33_Idempotency-And-Safe-Retries.md](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md) · [14_2PC-vs-Saga.md](../../07_Messaging/14_2PC-vs-Saga.md)

---

## 5. Primary fails. Walk through failover. How is data loss decided?

**Say it:**
"First detect: the cluster manager or the cloud platform sees missed heartbeats, and a quorum or witness decides the primary is really down, so we avoid a split brain. Second, choose the candidate: the replica that is most up to date and allowed to be primary, which in sync mode has every committed transaction. Third, promote it: it becomes writable, and the old primary is fenced so it cannot accept writes if it comes back. Fourth, redirect clients: through a listener or endpoint name, so apps reconnect without config changes. Data loss is decided by the replication mode. With sync commit to that replica, no acknowledged data is lost. With async, anything the replica had not received is lost, and that gap is the RPO. The old primary may hold transactions the new one never saw, so it must be re-synced or rebuilt and those transactions reconciled, not silently merged."

**Why it's true:**
- Failure detection is a trade-off: aggressive timeouts cause false failovers on a network blip, slow ones increase downtime. RTO is typically seconds to a couple of minutes for automatic failover.
- Split brain is the real danger: two nodes both think they are primary. A quorum, witness or lease prevents it.
- Application side: connection strings should use the listener or multi-subnet failover option, with connection retry, so existing connections break and new ones reach the new primary. In-flight transactions are lost, so writes need retries with idempotency. EF Core has `EnableRetryOnFailure` for transient errors.
- Replicas that lagged are promoted last. Some systems pick the most advanced one.
- After failover: check for lag on the other replicas, and verify the outbox and messaging still work. Unpublished messages in an outbox table survive in the DB, so they are sent after recovery.

```csharp
services.AddDbContext<EcDbContext>(o => o.UseSqlServer(conn, sql =>
    sql.EnableRetryOnFailure(maxRetryCount: 5, maxRetryDelay: TimeSpan.FromSeconds(10), errorNumbersToAdd: null)));
// connection string: ...;MultiSubnetFailover=True;   (against an availability group listener)
```

**Trap:** *"EF retry and a failover in the middle of SaveChanges. Can a row be written twice?"* → "It can if the commit happened but the ack was lost. So retried writes must be idempotent, and with a custom execution strategy I wrap the whole unit of work so it retries as one."

**More:** [4_Database-Replication.md, section 8 (failover, Multi-AZ)](../../02_Database/4_Database-Replication.md) · [31_Retry.md](../../08_HTTP-Resilience/31_Retry.md) · [33_Idempotency-And-Safe-Retries.md](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md) · [EC.Persistance ServiceRegistration.cs (UseSqlServer + MassTransit EF outbox)](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs)

---

## 6. 🧠 Can replication give you scalability for writes? Why or why not?

**Say it:**
"No. In primary-replica replication every write still goes to one primary, and each replica must replay every one of those writes. So replicas add read capacity and availability, but write capacity stays the same, and each replica actually does the same write work too. To scale writes I need to split the data: partitioning on one server to reduce contention and index size, or sharding across servers, so each shard has its own primary taking a part of the writes. There are also multi-primary setups, but they bring conflict resolution and consistency problems, so I treat them as a last resort. Before sharding I cut write cost: fewer indexes, batching, smaller rows, async work through a queue, and a bigger machine."

**Why it's true:**
- Replication = copies of the same data. Sharding = different data in different places. Different goals.
- Replicas add overhead to the primary (log shipping, and sync wait if synchronous).
- Typical read:write ratio is high, 90:10 or more, so read scaling solves most real problems. Do the maths on your own ratio first.
- Write bottlenecks are often log throughput, lock contention on hot rows, or too many indexes. Fix those before a new architecture.
- Sharding costs: shard key choice, cross-shard queries and transactions, resharding.

**Trap:** *"What about Cosmos or Aurora, they scale writes?"* → "Cosmos does by partitioning under the hood, so it is sharding I do not manage. Aurora's single-writer model still has one writer, so the answer is the same for a standard cluster."

**More:** [4_Database-Replication.md, section 2 (reads scale, writes do not)](../../02_Database/4_Database-Replication.md) · [15_Database-Partitioning.md](../../02_Database/15_Database-Partitioning.md) · [16_Database-Sharding.md](../../02_Database/16_Database-Sharding.md) · [16_Database-Sharding-PracticalPOC.md](../../02_Database/16_Database-Sharding-PracticalPOC.md)

---

## 7. How do you test that your app is correct under replica lag?

**Say it:**
"I do not wait for production to show me. I create lag on purpose and check that the user-visible behaviour is still correct. In a test environment I can pause data movement to a secondary, or put a proxy in front of the replica that adds delay, and then run the key scenarios: update a profile then read it, create then open, a workflow that reads status. I assert read-your-writes holds, so the app falls back to the primary or uses the returned object. I also write an integration test where the read context is pointed at a deliberately stale copy, which is a cheap way to catch code that reads from the replica when it should not. And in production I watch lag as a metric and alert on it, and run game days where I add lag in staging."

**Why it's true:**
- Tools: pausing movement on the secondary in a test AG, a latency proxy such as Toxiproxy between app and replica, or a fake read context that returns a snapshot taken earlier.
- Unit-level: a fake `IReadRouter` that always says "stale" must still pass flows that need fresh data.
- What to assert: no "not found" right after create, no old value after update, no wrong decision in validation, and no error banner shown to the user.
- Chaos in staging: long batch job plus read traffic, then watch the heartbeat lag and the app's fallback rate.
- The strongest signal is a metric: "reads routed to primary because of lag" and "stale-read bugs reported" both go to a dashboard.

```csharp
[Fact]
public async Task Update_then_read_returns_new_value_even_when_replica_is_stale()
{
    await using var app = new TestApp(replicaLag: TimeSpan.FromSeconds(30));   // read context points at a stale copy
    await app.Client.PutAsJsonAsync("/profile", new { Name = "New" });
    var profile = await app.Client.GetFromJsonAsync<ProfileDto>("/profile");
    Assert.Equal("New", profile!.Name);   // passes only if read-your-writes routing works
}
```

```sql
-- Test environment only: stop a secondary from applying changes, then resume
ALTER DATABASE [AppDb] SET HADR SUSPEND;   -- run on the secondary
ALTER DATABASE [AppDb] SET HADR RESUME;
```

**Trap:** *"Your tests run on a single local DB, so lag never happens. What now?"* → "Then the tests prove nothing about it. I add the stale-copy fake or a latency proxy in CI so the lag path is exercised."

**More:** [4_Database-Replication.md, section 4](../../02_Database/4_Database-Replication.md) · [6_CQRS.md, section 4 (levels, stale reads)](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [CaseReadService.cs (swap point for a stale or replica source)](../../../../CoreApplication/EC.Persistance/CaseReadService.cs)

---

### Quick recall
Stale profile = lag: return the object from the write, pin reads to primary for a short window, keep must-be-fresh reads on primary. Replica only if seconds-old is harmless; default to primary. Lag 30s: heartbeat metric, route to primary, small batches, retry on not-found. Sync = zero loss but slower and can stall; async = fast but non-zero RPO; payments get a sync standby plus idempotency. Failover: detect, quorum, promote, fence old primary, redirect via listener, reconcile. Replication does not scale writes, sharding does. Test lag with suspended secondary, latency proxy, stale-copy fake.

Next: Topic 4, Caching (Redis).
