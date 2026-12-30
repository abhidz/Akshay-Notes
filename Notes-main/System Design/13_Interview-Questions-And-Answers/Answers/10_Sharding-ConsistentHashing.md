# 10. Partitioning, Sharding, Consistent Hashing: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 10)
Notes: [15_Database-Partitioning](../../02_Database/15_Database-Partitioning.md), [16_Database-Sharding](../../02_Database/16_Database-Sharding.md), [CrossShardReads](../../02_Database/16_Database-Sharding-CrossShardReads.md), [Sharding POC plan](../../02_Database/16_Database-Sharding-PracticalPOC.md), [18_Consistent-Hashing](../../02_Database/18_Consistent-Hashing.md), [Ring mechanics](../../02_Database/18_Consistent-Hashing-RingMechanics.md)

**Honest scope note:** in this repo, partitioning, sharding and consistent hashing are concept notes and a POC plan. There is no running sharded code. So every "Say it" below is the technically correct answer, phrased so you can say "here is how I would do it", not "here is what I built".

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

---

## 1. 🔥 Your orders table has 2 billion rows and queries are slow. Before sharding, what do you try?

**Say it:**
"I do not touch sharding first. I find which queries are slow and why. I look at the actual execution plans, the top queries by total time in Query Store, and wait stats. Most of the time it is one of five things. A missing or non-covering index causing key lookups. Stale statistics or parameter sniffing. Offset pagination that scans millions of rows. A query that scans the whole history when 95% of reads touch the last few months. Or reporting queries running on the same server as the OLTP traffic. So my order is: fix indexes and plans, switch to keyset pagination, add a cache for hot reads, move reports to a read replica, then partition by date so recent data is small and old data can be archived cheaply. Only after that, if write volume or total size really exceeds one server, I shard. Each step has to show a number that improves, like p95 latency or logical reads."

**Why it's true:**
- 2 billion rows is not automatically a problem. A B-tree index seek on 2 billion rows is about 4 to 5 levels deep, so a well-indexed point lookup is still milliseconds. The pain is scans, key lookups and maintenance.
- Covering indexes with `INCLUDE` remove key lookups. Filtered indexes help when queries target a status like `Open`.
- Keyset pagination (`WHERE (CreatedAt, Id) < (@lastCreatedAt, @lastId)`) costs the same on page 1 and page 100000. `OFFSET 5000000` has to read and throw away 5 million rows.
- Date partitioning gives partition elimination for time-bounded queries, per-partition index maintenance, and cheap archival with `SWITCH`.
- Sharding is last because it removes joins, transactions and simple queries. It is a one-way door.

```sql
-- Which queries cost the most in total? (Query Store must be on)
SELECT TOP 10 qt.query_sql_text,
       SUM(rs.count_executions * rs.avg_duration) / 1000.0 AS total_ms,
       SUM(rs.count_executions * rs.avg_logical_io_reads)    AS total_reads
FROM sys.query_store_query_text qt
JOIN sys.query_store_query q  ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan  p  ON p.query_id = q.query_id
JOIN sys.query_store_runtime_stats rs ON rs.plan_id = p.plan_id
GROUP BY qt.query_sql_text
ORDER BY total_ms DESC;
```

```csharp
// Keyset pagination in EF Core: constant cost per page
var page = await db.Orders
    .Where(o => o.CustomerId == customerId &&
               (o.CreatedAt < lastCreatedAt || (o.CreatedAt == lastCreatedAt && o.Id < lastId)))
    .OrderByDescending(o => o.CreatedAt).ThenByDescending(o => o.Id)
    .Take(50)
    .AsNoTracking()
    .ToListAsync(ct);
```

**More:** notes [Covering index and INCLUDE](../../02_Database/2_Covering-Index-And-Included-Columns.md), [Selectivity and execution plans](../../02_Database/3_Selectivity-And-Execution-Plans.md), [Pagination: offset vs keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md), [Database partitioning, section 1 (the problem)](../../02_Database/15_Database-Partitioning.md), [Sharding, section 5 (what companies do before sharding)](../../02_Database/16_Database-Sharding.md).

**Trap:** *"The team says sharding is the only way."* → "Show me the plan and the wait stats first. If the working set fits in memory and the queries are indexed, one big server with replicas goes very far. Sharding is for when one primary cannot take the write volume or the data size."

---

## 2. Partitioning vs sharding: what problem does each solve?

**Say it:**
"Partitioning splits one table into pieces inside one database server. It is transparent to the application. My LINQ or SQL does not change. It solves manageability and some query speed: partition elimination, cheap archiving, rebuilding one partition at a time, putting cold data on cheaper storage. Sharding splits data across several separate servers. It solves capacity: when total writes, CPU, IOPS or storage exceed what one machine can do, or when I need isolation or data residency. The big difference is that sharding is not transparent. The app or a router has to know which shard to talk to, and cross-shard joins and transactions become my problem."

**Why it's true:**
- Partitioning does not add CPU, memory or IOPS. It is still one server and one failure domain.
- Sharding adds capacity and shrinks the blast radius, because a shard outage hits only its tenants.
- Replicas scale reads only. Writes still go to one primary. Sharding is how writes scale horizontally.
- They combine. A large shard can itself use date partitioning inside.

| | Partitioning | Sharding |
|---|---|---|
| Where | One server, one table split | Many servers |
| App aware? | No | Yes (routing) |
| Solves | Maintenance, archive, scan size | Write and storage capacity, isolation, residency |
| Cross-piece transaction | Normal ACID | Saga or 2PC |

**More:** notes [Partitioning, sections 1 and 2](../../02_Database/15_Database-Partitioning.md), [Sharding, sections 1 to 3](../../02_Database/16_Database-Sharding.md). Doing partitioning from day one is cheaper than retrofitting, see the "cost is front-loaded" table in the partitioning note.

**Trap:** *"Does partitioning make a query faster?"* → "Only if the query filters on the partition column so the optimizer can skip partitions. A query without that filter can be slightly slower because it touches every partition."

---

## 3. 🔥 How do you choose a shard key? What makes a bad one?

**Say it:**
"A good shard key has four properties. High cardinality so data spreads. Even distribution so no shard is hot. It appears in almost every query, so most reads and writes hit exactly one shard. And it is stable, because changing a row's key means moving it between servers. For a multi-tenant SaaS, `TenantId` is the usual answer because tenants rarely query across each other and it gives isolation. Bad keys are: a monotonically increasing value like `CreatedAt` or an identity column with range sharding, because all new writes pile on the last shard. A low-cardinality value like `Country` or `Status`. A value that changes, like `Email`. And the most common mistake, a key that most queries do not include, which turns every query into a scatter-gather."

**Why it's true:**
- Range sharding by time creates a permanent hot shard for inserts. Hash sharding spreads writes but loses range scans on that key.
- Skew is real. 90% of tenants may be tiny and a few huge. Distribution of the key's values matters, not just its type.
- Look-up by something other than the shard key needs a plan. Options from the POC note: encode the shard in the ID (for example `AM-00042`), keep a global lookup table (which then must scale), or scatter-gather.
- Encoding the shard in the ID is cleanest. A Snowflake-style ID can reserve bits for a logical shard.

```csharp
// Logical shard id is part of the identifier, so GetById needs no lookup
public readonly record struct CaseId(int Shard, long Sequence)
{
    public override string ToString() => $"{Shard:D4}-{Sequence}";
    public static CaseId Parse(string s) { var p = s.Split('-'); return new(int.Parse(p[0]), long.Parse(p[1])); }
}
```

**More:** notes [Sharding POC plan, "the thing that would break this"](../../02_Database/16_Database-Sharding-PracticalPOC.md), [Unique ID generation](../../02_Database/12_Unique-ID-Generation.md), [Multi-tenancy, the three models](../../02_Database/15_Multi-Tenancy.md).

**Trap:** *"Why not shard by case name A-M and N-Z like in your POC plan?"* → "It is fine to teach routing, but range by first letter is skewed (many names start with common letters) and redrawing the ranges later moves data. In production I use a hash of a stable key, mapped to many logical buckets."

---

## 4. Hot shard: one tenant is 40% of traffic. What do you do?

**Say it:**
"First I confirm it is real: per-shard CPU, IOPS and p95, and per-tenant request rate. Then I pick the least invasive fix. Short term, I move that big tenant onto a dedicated shard so they stop hurting the others, which is a normal tenant-to-shard directory change. I also add rate limits or quotas per tenant so one tenant cannot take 40% by accident. I cache their hot reads. Medium term, if one tenant is bigger than any single shard can handle, I split that tenant internally with a secondary key, for example `(TenantId, hash(CaseId) % 8)`, so their data spreads over several shards. That costs me tenant-wide queries, which become scatter-gather, so I only do it for the few giants."

**Why it's true:**
- A directory (lookup table) from tenant to shard is what makes moving one tenant possible. Pure hashing cannot move a single key.
- Hybrid is common: hash by default, directory overrides for special tenants.
- Noisy neighbour is also solved by quotas, bulkheads and separate connection pools, not only by moving data.
- Hot key in a cache is a similar problem. Same idea: replicate or split the key.

```csharp
public sealed class ShardDirectory(IShardMapStore store, IMemoryCache cache)
{
    public async Task<string> ResolveAsync(Guid tenantId, CancellationToken ct)
    {
        // override first (big tenants), then default hash bucket
        return await cache.GetOrCreateAsync($"shard:{tenantId}", async e =>
        {
            e.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            return await store.FindOverrideAsync(tenantId, ct)
                   ?? store.ShardForBucket(Bucket(tenantId));
        })!;
    }
    static int Bucket(Guid id) => (int)(System.IO.Hashing.XxHash32.HashToUInt32(id.ToByteArray()) % 1024);
}
```

**More:** notes [Multi-tenancy, section 4 noisy neighbour](../../02_Database/15_Multi-Tenancy.md), [Redis hot key](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md), [Rate limiting](../../04_APIs-And-Realtime/14_RateLimiting.md). `System.IO.Hashing` is a NuGet package.

**Trap:** *"Why not just add more shards?"* → "More shards do not help if one tenant maps to one shard. The key is the unit of distribution, so the hot unit itself has to be split or isolated."

---

## 5. A query needs data from many shards. How is it executed and what does it cost?

**Say it:**
"It becomes scatter-gather. The app sends the same query to every shard in parallel, each shard returns a partial result, and the app merges. Latency is the slowest shard, not the sum, so one slow or down shard hurts the whole query unless I set timeouts and decide whether partial results are acceptable. The hard parts are in the merge. Sorting means re-sorting the combined set. Pagination means over-fetching: page 2 overall is not page 2 from each shard. Aggregates mean each shard returns partials and I combine them, for example sum of counts. So the cost is more network calls, more memory in the app, and tail latency. Real systems avoid this: most queries are single-shard by key design, and cross-shard reports go to a separate read model or warehouse fed by events or CDC."

**Why it's true:**
- Tail latency amplification: if each shard has p99 of 100 ms, a query hitting 20 shards sees that p99 much more often. The probability that at least one shard is slow grows with fan-out.
- `AVG` must be computed as `SUM` and `COUNT` per shard, never an average of averages.
- Top-N across shards: each shard returns its top N (plus offset), the app takes the top N overall.
- Keyset pagination works better than offset here: pass the last key to every shard.

```csharp
// Parallel fan-out with a per-shard timeout, then merge
var tasks = shards.Select(async s =>
{
    using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
    cts.CancelAfter(TimeSpan.FromSeconds(2));
    await using var db = factory.Create(s);
    return await db.Cases.Where(c => c.Status == Status.Open)
                         .OrderByDescending(c => c.CreatedAt).Take(pageSize)
                         .AsNoTracking().ToListAsync(cts.Token);
});
var partials = await Task.WhenAll(tasks);
var page = partials.SelectMany(x => x).OrderByDescending(c => c.CreatedAt).Take(pageSize);
```

**More:** note [Cross-shard reads (scatter-gather)](../../02_Database/16_Database-Sharding-CrossShardReads.md), [Sharding POC plan](../../02_Database/16_Database-Sharding-PracticalPOC.md). Related: [Pagination keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md), [CQRS read model](../../10_Architecture-And-Distributed-Theory/6_CQRS.md).

**Trap:** *"One shard times out. Return partial data?"* → "Depends on the use case. For a dashboard, yes, with a clear 'partial' flag. For a financial report, no, fail the request. I decide per endpoint and make it explicit."

---

## 6. How do you do a transaction across shards?

**Say it:**
"Best answer: avoid it by choosing the shard key so that one business operation touches one shard. If I cannot, I do not use distributed transactions. Two-phase commit through MSDTC holds locks on every participant until all confirm, one slow or dead shard blocks everyone, it scales badly, and many managed databases do not support it. Instead I use a saga: a sequence of local transactions, one per shard, each followed by an event, with compensating actions if a later step fails. To make 'commit locally and publish the event' reliable, I use the transactional outbox. Consumers are idempotent because messages are delivered at least once. I am honest with the business that this is eventual consistency, so a reader can briefly see partial state."

**Why it's true:**
- Two databases on the same SQL Server instance can share one T-SQL transaction. Different servers cannot, without MSDTC.
- Saga gives eventual consistency with compensation, not atomicity. Design compensations that can always succeed (cancel, refund, release reservation).
- Outbox writes the business row and an `OutboxMessage` row in one local transaction, a background publisher sends it. Inbox or idempotency keys on the consumer handle duplicates.
- Saga timeouts matter: a step that never answers needs a timeout and a compensation path.

```csharp
// One local transaction on shard A: business row + outbox row
await using var tx = await dbA.Database.BeginTransactionAsync(ct);
dbA.Orders.Add(order);
dbA.Outbox.Add(OutboxMessage.From(new OrderPlaced(order.Id, order.TotalAmount)));
await dbA.SaveChangesAsync(ct);
await tx.CommitAsync(ct);
// A publisher sends OrderPlaced; the consumer on shard B reserves stock idempotently
// and replies StockReserved or StockFailed (which triggers compensation on shard A).
```

**More:** notes [Sharding, section 4 (cross-shard transactions)](../../02_Database/16_Database-Sharding.md), [2PC vs Saga](../../07_Messaging/14_2PC-vs-Saga.md), [Outbox pattern](../../07_Messaging/2_Outbox-Pattern.md), [Inbox and idempotent consumers](../../07_Messaging/43_Inbox-And-Idempotent-Consumers.md), [Saga timeouts](../../07_Messaging/45_Saga-Timeouts.md), [Orchestration saga: customer onboarding](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md).

**Trap:** *"So money transfer between two shards is a saga?"* → "Yes, usually as debit with a hold, credit, then confirm, with compensation. Many payment systems keep a single ledger per account and use idempotent transfers, because partial states on money are costly."

---

## 7. Resharding with zero downtime: how?

**Say it:**
"I make it boring by never hashing directly to physical servers. I hash to many logical buckets, say 1024, and keep a map from bucket to physical shard. Adding capacity then means moving whole buckets, not rehashing keys. The move itself is expand and contract. One: copy the bucket to the new shard in the background (snapshot plus change capture to catch up). Two: dual-write or briefly pause writes for that bucket and verify row counts and checksums. Three: flip the map entry for that bucket, which readers pick up through a short-lived cache. Four: keep the old copy for a while for rollback, then delete it. I move one bucket at a time, throttled, watching latency. Every step must be reversible."

**Why it's true:**
- Fixed number of logical shards (many more than servers) is the practical idea behind Redis Cluster's 16384 hash slots and many sharded databases.
- Catch-up needs ordered change capture: SQL Server CDC or change tracking, or the app dual-writes through the outbox.
- The brief cutover is the risky part: stale routing caches cause writes to the old shard. Use a version on the shard map and reject writes to a bucket that is no longer owned.
- Verify with row counts plus hash checksums per key range, not just counts.
- Backfill throttling protects production. Run moves off-peak.

```csharp
public sealed record BucketAssignment(int Bucket, string Shard, long MapVersion, BucketState State); // Active | Moving | ReadOnly

// Writer checks ownership at write time; a stale router gets a retryable error
if (assignment.State == BucketState.ReadOnly || assignment.MapVersion != currentMapVersion)
    throw new ShardMovedException(assignment.Bucket);   // client refreshes the map and retries
```

**More:** notes [Consistent hashing, why `% N` fails](../../02_Database/18_Consistent-Hashing.md), [Ring mechanics](../../02_Database/18_Consistent-Hashing-RingMechanics.md), [Sharding POC plan (shard resolver and config map)](../../02_Database/16_Database-Sharding-PracticalPOC.md). Verify the exact change-capture tool for your SQL Server edition (CDC needs a certain edition and has log reader overhead).

**Trap:** *"What if a write arrives during the cutover?"* → "The bucket is marked read-only for a very short window, or writes are dual-written. Writers carry the map version, and a stale one is rejected and retried against the new owner."

---

## 8. Why does `hash(key) % N` fail when you add a server, and how does consistent hashing fix it?

**Say it:**
"With `hash(key) % N`, the owner of a key depends on N. Change N from 5 to 6 and for almost every key the remainder changes, so almost every key maps to a different server. About N out of N+1 keys move, which is more than 80% going from 5 to 6. For a cache that means it is suddenly cold, every client misses together and the database gets a stampede. For a database it means a huge data migration. Consistent hashing places both servers and keys on a ring, and a key belongs to the first server clockwise from it. The ring size is fixed and does not depend on the server count. Adding a server only takes keys from the one gap before it, so about 1/N of the keys move, and removing a server hands only its keys to the next neighbour."

**Why it's true:**
- Worked example from my notes: `hash("V") = 23`. `23 % 5 = 3`, `23 % 6 = 5`. The hash did not change, the divisor did.
- Ring math: the ring position is `hash(key) % RingSize` (or the raw 32-bit or 64-bit hash), independent of server count. The server is found by a clockwise search (binary search over a sorted list of server positions).
- Movement drops from nearly everything to about `K / N` keys, where K is the total key count.
- Use a stable hash. In .NET, `string.GetHashCode()` is randomised per process, so it must never be used for routing. Use XxHash, Murmur, or SHA-based hashing.

```csharp
public sealed class HashRing
{
    private readonly SortedDictionary<uint, string> _ring = new();
    private uint[] _keys = [];

    public void Add(string node, int vnodes = 150)
    {
        for (var i = 0; i < vnodes; i++)
            _ring[Hash($"{node}#{i}")] = node;
        _keys = _ring.Keys.ToArray();
    }

    public string Get(string key)
    {
        var h = Hash(key);
        var idx = Array.BinarySearch(_keys, h);
        if (idx < 0) idx = ~idx;              // first position >= h
        if (idx == _keys.Length) idx = 0;     // wrap around the ring
        return _ring[_keys[idx]];
    }

    static uint Hash(string s) => System.IO.Hashing.XxHash32.HashToUInt32(System.Text.Encoding.UTF8.GetBytes(s));
}
```

**More:** notes [Consistent hashing, section 1 (worked proof with "V")](../../02_Database/18_Consistent-Hashing.md), [Ring mechanics (4 servers, key moves only in one gap)](../../02_Database/18_Consistent-Hashing-RingMechanics.md). The code sample above is illustrative, not in the repo.

**Trap:** *"Does consistent hashing balance load?"* → "Not by itself. With one point per server, slices can be very uneven. That is why we use virtual nodes."

---

## 9. What are virtual nodes and what problem do they solve?

**Say it:**
"If each server is placed on the ring once, its slice depends on where the hash happened to land, so one server may own a huge arc and another a tiny one. Load is uneven. And when a server dies, all its keys fall onto a single neighbour, which can overload it and cascade. Virtual nodes fix both. Each physical server is hashed onto the ring many times, typically 100 to 200 points. Then each server owns many small arcs scattered around the ring, so the load averages out. When a server dies, its many small arcs go to many different neighbours, so the extra load is spread. Virtual nodes also let me give a bigger machine more points, which gives it proportionally more traffic."

**Why it's true:**
- Variance of load drops roughly with the square root of the number of vnodes per server. A few hundred vnodes usually gets distribution within some percent of ideal. Treat exact numbers as 'verify for your hash and cluster size'.
- Cost: more ring entries to store and search, and slightly more complex metadata. Binary search stays O(log n) so it is cheap.
- Weighted nodes: vnode count proportional to capacity.
- Replication on a ring (Dynamo style): the next distinct physical nodes clockwise hold the replicas, so vnodes of the same server must be skipped.

**More:** notes [Ring mechanics, "Virtual nodes (practical detail)"](../../02_Database/18_Consistent-Hashing-RingMechanics.md). The `HashRing` sample in question 8 takes a `vnodes` argument.

**Trap:** *"Why 150 and not 10,000?"* → "Diminishing returns. Memory and rebalancing metadata grow while balance barely improves. I would measure the distribution for my key set and pick the smallest count that gives acceptable skew."

---

## 10. 🧠 Where do you see consistent hashing in real systems (caches, load balancers, databases)?

**Say it:**
"Several places. Distributed caches: Memcached clients commonly use consistent hashing (ketama style) so adding a cache node does not flush the whole cache. Dynamo-style databases, Cassandra and DynamoDB, place data on a ring, with vnodes and replicas on the next nodes. Load balancers use it for session affinity or cache locality: NGINX has `hash $request_uri consistent`, and Envoy has ring hash and Maglev. CDNs use it to route a URL to the same edge cache. One precision point: Redis Cluster does not use a classic ring. It uses a fixed 16384 hash slots, `CRC16(key) mod 16384`, and assigns slots to nodes, so moving capacity means moving slots. It solves the same problem, only movement of a small part of the keys, with an explicit table instead of a ring."

**Why it's true:**
- Hash slots are the 'fixed number of logical buckets' variant. Easier to reason about and to migrate than a ring, at the cost of a slot map to maintain.
- Load balancer example: you want requests for the same product page to hit the same cache server. `hash(uri) % N` would reshuffle on every scale event, consistent hashing would not.
- Kafka does not use consistent hashing for partition choice: producers default to `hash(key) % partitionCount`, which is why adding partitions to a topic breaks key-to-partition ordering. This is a good trap example.
- Orleans and Akka cluster sharding use similar ideas for actor placement. State this generally.

```nginx
upstream cache_pool {
    hash $request_uri consistent;     # ketama-style consistent hashing
    server cache1:8080;
    server cache2:8080;
    server cache3:8080;
}
```

**More:** notes [Ring mechanics, "Where you'd actually see this"](../../02_Database/18_Consistent-Hashing-RingMechanics.md), [Nginx load balancer](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md), [Redis caching](../../03_Caching-And-CDN/5_Redis-Caching.md), [Kafka basics](../../07_Messaging/23_Kafka-Basics.md). Correction to flag: the consistent-hashing note lists Redis Cluster as an example. Redis Cluster actually uses hash slots (verify against current Redis docs).

**Trap:** *"Kafka key ordering and adding partitions?"* → "Default partitioner is `hash(key) % partitions`. Adding partitions changes the mapping, so the same key can land on a new partition and per-key order across the change is lost."

---

## 11. Time-based partitioning for an audit log: how do you archive and drop old data with no downtime?

**Say it:**
"I partition the audit table by month on the timestamp column with `RANGE RIGHT`, and keep a sliding window. A job creates future partitions ahead of time with `SPLIT RANGE`. To archive, I `SWITCH` the oldest partition into an identical staging table. That is a metadata-only operation, so it takes milliseconds whatever the row count. Then I export the staging table to cheap storage like blob as Parquet or a backup, and `TRUNCATE` or drop it. No row-by-row `DELETE`, no log explosion, no long locks. Then I `MERGE RANGE` the empty boundary. Rules I must respect: the staging table needs the same columns, indexes and filegroup, a check constraint that matches the boundary, and the partition column must be part of the clustered key and every unique index."

**Why it's true:**
- A large `DELETE` is slow, writes huge transaction log, escalates locks, and blocks readers. `SWITCH` avoids all of that.
- SQL Server 2016 and later also allows `TRUNCATE TABLE ... WITH (PARTITIONS (n))` to remove a partition's rows directly.
- `SWITCH` needs a brief schema-modification lock. Set a lock timeout and retry, so it does not queue behind a long query and block everything.
- Always keep empty partitions at both ends so `SPLIT` and `MERGE` move no data.
- Retrofitting partitioning onto an existing huge table is a one-time expensive rebuild, so decide early.
- Compliance: retention rules (for example keep 7 years) should drive the window, and the archived files need integrity checks.

```sql
CREATE PARTITION FUNCTION pf_audit_month (datetime2(0))
AS RANGE RIGHT FOR VALUES ('2026-01-01','2026-02-01','2026-03-01');

CREATE PARTITION SCHEME ps_audit_month AS PARTITION pf_audit_month ALL TO ([PRIMARY]);

CREATE TABLE dbo.AuditLog (
    Id bigint IDENTITY NOT NULL,
    CreatedAt datetime2(0) NOT NULL,
    Payload nvarchar(max) NULL,
    CONSTRAINT PK_AuditLog PRIMARY KEY CLUSTERED (CreatedAt, Id)   -- partition column in the key
) ON ps_audit_month (CreatedAt);

-- monthly job
ALTER PARTITION SCHEME ps_audit_month NEXT USED [PRIMARY];
ALTER PARTITION FUNCTION pf_audit_month() SPLIT RANGE ('2026-04-01');   -- add next month, empty so instant

SET LOCK_TIMEOUT 5000;
ALTER TABLE dbo.AuditLog SWITCH PARTITION 1 TO dbo.AuditLog_Staging;    -- metadata only
-- export AuditLog_Staging to blob, verify, then:
TRUNCATE TABLE dbo.AuditLog_Staging;
ALTER PARTITION FUNCTION pf_audit_month() MERGE RANGE ('2026-01-01');
```

```csharp
// EF Core does not model partitions. The app queries the table normally;
// run the maintenance job with raw SQL from a scheduled job (only one instance should run it).
await db.Database.ExecuteSqlRawAsync("EXEC dbo.usp_RollAuditPartitions", ct);
```

**More:** note [Database partitioning, sections 2 and 3 (SWITCH is metadata-only, requirements, front-loaded cost)](../../02_Database/15_Database-Partitioning.md). The scheduled job needs a single runner, see [12 Consensus and leader election, question 1](12_Consensus-LeaderElection.md).

**Trap:** *"SWITCH failed with an error about constraints."* → "The staging table must match schema, indexes and filegroup, and have a check constraint proving all rows fall inside the partition's boundaries. SQL Server refuses rather than silently copying."

---

### Quick recall
Before sharding: plans, indexes, keyset pagination, cache, replicas, date partitioning. Partitioning = one server, transparent, manageability. Sharding = many servers, capacity, not transparent. Shard key: high cardinality, even, in every query, stable; avoid time and low-cardinality keys. Hot tenant: dedicated shard via directory, quotas, or sub-split. Cross-shard read = scatter-gather, slowest shard wins, merge in app. Cross-shard write = saga plus outbox, not 2PC. Reshard with many logical buckets and a bucket-to-shard map, move one bucket at a time. `% N` moves almost everything, ring moves about 1/N. Vnodes balance load and spread failure. Redis Cluster uses 16384 slots. Audit log: monthly partitions, SWITCH to archive, SPLIT/MERGE the window.

Next: Topic 11, Multi Data Center and CAP.
