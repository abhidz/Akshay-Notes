# 16. Estimation, SQL vs NoSQL, Unique IDs: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 16)
Notes: [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md), [11_SQL-vs-NoSQL](../../02_Database/11_SQL-vs-NoSQL.md), [12_Unique-ID-Generation](../../02_Database/12_Unique-ID-Generation.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** where to read the detail and the real code in this repo.

**Honesty note.** Estimation answers are assumptions plus arithmetic, so say the assumptions out loud and invite correction. Latency and throughput figures are rough orders of magnitude, not benchmarks. Items marked *verify* depend on version or provider limits that change.

---

## 1. 🔥 10 million daily active users each make 20 requests. Estimate peak QPS, storage per year and bandwidth. State your assumptions.

**Say it:**
"I will state assumptions first. 10 million DAU, 20 requests each, so 200 million requests a day. A day is about 86,400 seconds, I round to 100,000, so average QPS is about 2,000. Peak is 2 to 3 times average, so I plan for about 6,000 QPS. Now reads and writes: I assume 90 percent reads, so about 5,400 read QPS and 600 write QPS at peak. For storage, say each user creates 2 new records a day of about 1 KB. That is 20 million records a day, 20 GB a day, about 7 TB a year raw. With indexes at 1.5 times and 3 replicas, that is roughly 30 TB a year in total disk. For bandwidth, if an average response is 5 KB, peak outgoing is 6,000 times 5 KB, 30 MB per second, which is 240 Mbps, and about 860 GB a day at average rate. That is why I would use paging, compression and a CDN for static and file content, and keep attachments in blob storage, not the database."

**Why it's true:**
- Quick conversions: 1 million requests a day is about 12 per second. 200 million is about 2,300, I round to 2,000.
- Peak factor depends on the product. Consumer apps with evening spikes or sale events can be much higher, so I ask.
- Bandwidth uses bytes, NICs use bits: 30 MB/s times 8 is 240 Mbps. A 1 Gbps NIC is about 125 MB/s, so it fits, but I still spread across instances.
- Egress is billed per GB, so 860 GB a day is a real cost line. Compression gives 5 to 10 times on JSON.
- The conclusion matters more than the numbers: 6,000 QPS means multiple app instances, a cache and read replicas. It is not a single server any more.

```csharp
// keep the arithmetic explicit, easy to explain on a whiteboard
long dau = 10_000_000, reqPerUser = 20;
double avgQps  = dau * reqPerUser / 100_000.0;      // ~2,000
double peakQps = avgQps * 3;                         // ~6,000
double writesPerDayGb = dau * 2 * 1.0 / 1_000_000;   // 2 rows x 1 KB = 20 GB/day
double peakMBps = peakQps * 5 / 1000;                // 5 KB response -> 30 MB/s
```

**Trap:** *"Why divide by 100,000 and not 86,400?"* → "It is a rounding that keeps mental maths fast and errs on the safe side by about 14 percent. I say so, then move on."

**More:** [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md) (Pieces 2 to 4, the "Check" line for the 10M DAU case and the cheat sheet).

---

## 2. How many app servers and database shards would that need, roughly?

**Say it:**
"App servers: peak 6,000 QPS divided by what one instance handles. I assume 500 to 1,000 QPS for a typical .NET API doing a cache or DB call per request, but I would load test to get the real number. So 6 to 12 instances. Then I add headroom: run at about 50 to 60 percent of capacity at peak, and plan for losing one availability zone, so about 12 to 18 instances over 3 zones. Autoscale on CPU and request latency. For the database, I look at the numbers rather than guess shards. 600 write QPS at peak is modest for one SQL Server. The reads, 5,400 QPS, are mostly absorbed by a Redis cache and read replicas. Storage is the bigger driver: about 7 TB a year raw. So at launch I would likely have zero shards: one primary with a few read replicas, partitioned large tables, and archival. I would shard, probably by tenant or customer id, when one node can no longer handle write IOPS or the data size, which with 7 TB a year is maybe year 2 or 3. I would say that out loud and say sharding is the last step."

**Why it's true:**
- Per-instance QPS varies hugely: a CPU-bound endpoint may do 200, a cached lookup 2,000+. Measure p95 at a target CPU.
- Shard count comes from storage per node (comfortable size, backup and restore time), write IOPS, and connection count, not read QPS, because reads scale with replicas and cache.
- Restore time is a real limiter: a 20 TB database takes hours to restore, which pushes you to partition or shard earlier.
- Sharding costs: cross-shard queries and transactions, resharding pain, and a routing layer.

**Trap:** *"So 6,000 QPS means 6 shards?"* → "No. QPS and shards are different axes. Shards come from write volume and data size."

**More:** [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md) (Extras, number of servers), [4_Database-Replication](../../02_Database/4_Database-Replication.md), [16_Database-Sharding](../../02_Database/16_Database-Sharding.md), [15_Database-Partitioning](../../02_Database/15_Database-Partitioning.md), [5_Redis-Caching](../../03_Caching-And-CDN/5_Redis-Caching.md).

---

## 3. Which latency numbers do you keep in your head (memory, SSD, same-DC network, cross-region) and how do they shape a design?

**Say it:**
"I keep orders of magnitude, not exact values. Memory access is about 100 nanoseconds. An SSD random read is about 100 microseconds, a thousand times slower than memory. A round trip inside the same data center is about 0.5 milliseconds. A Redis call is typically under a millisecond end to end. A spinning disk seek is about 10 milliseconds. A cross-region round trip is tens to hundreds of milliseconds: roughly 70 to 100 ms between the US coasts and Europe, and about 200 ms or more between India and the US. These shape design. A chatty call pattern inside a request multiplies the network cost, so N+1 queries or 20 sequential service calls kill latency. Cross-region synchronous calls on the hot path are expensive, so I keep data close to users with replicas, CDN and caching. And a cache hit in memory beats a database hit by orders of magnitude, so caching the hot read path is the first lever."

**Why it's true:**
- Rough list I recite: L1 cache about 1 ns, main memory about 100 ns, SSD read about 100 µs, same-DC round trip about 500 µs, HDD seek about 10 ms, cross-continent round trip about 100 to 200 ms. Treat as approximate and hardware dependent.
- Sequential reads are much faster than random reads. That is why append-only logs (Kafka, WAL) are fast.
- Compression and serialization cost CPU but save network. Worth it across regions, often not within one rack.
- Tail latency: with 10 parallel calls, the slowest decides. If each has 1 percent chance of being slow, the request has about 10 percent chance of being slow. Use timeouts and hedging.
- Budget thinking: an API with 200 ms p95 target and 3 DB calls at 5 ms and 2 service calls at 20 ms is fine; 15 sequential calls is not.

```csharp
// removing sequential round trips: independent calls run together
var userTask = userSvc.GetAsync(id, ct);
var ordersTask = orderSvc.GetRecentAsync(id, ct);
await Task.WhenAll(userTask, ordersTask);   // 1 x network latency instead of 2 x
```

**Trap:** *"Why do you not quote exact numbers?"* → "They shift with hardware and cloud, and the ratios are what drive decisions. I measure in the real environment."

**More:** [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md), [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md), [5_Redis-Caching](../../03_Caching-And-CDN/5_Redis-Caching.md), [28_CDN](../../03_Caching-And-CDN/28_CDN.md), [30_Timeouts](../../08_HTTP-Resilience/30_Timeouts.md).

---

## 4. 🔥 When would you pick NoSQL over SQL Server? Give a case where you would choose SQL even at scale.

**Say it:**
"My default is SQL Server, because most business data is relational and needs transactions and ad-hoc queries. I pick NoSQL for a specific need. One: very high write volume or data size that is hard to shard in SQL, like events, time series, activity feeds, IoT or chat history, where Cassandra or DynamoDB style stores fit. Two: access is almost always by a single key with simple lookups, and I want predictable single-digit millisecond latency at any scale, like sessions, carts, user profiles. Three: the data shape varies a lot or changes often, like a product catalog with different attributes per category, where a document store helps. Four: multi-region active-active writes. I give up joins, multi-row transactions and flexible queries for that. And I choose SQL even at scale for money, orders, inventory and anything with many relationships and reporting, for example a payments ledger. Large companies run huge relational systems with sharding, replicas and caching, because correctness and flexible queries are worth the cost. Scale alone is not a reason to leave SQL."

**Why it's true:**
- The real reason to choose NoSQL is scale and access pattern, not "SQL is old". Often the answer is both: SQL Server as source of truth, Redis for hot reads, blob for files, search for text.
- NoSQL needs you to design for your queries up front. A new query pattern can mean a new table or a re-model, unlike SQL where you add an index.
- Eventual consistency: reads can be stale. DynamoDB lets you choose a strongly consistent read per call at higher cost. Cosmos DB offers tunable consistency levels.
- The cost of two stores: data sync (outbox or CDC), two skill sets, two sets of backups.
- Case management in this repo is SQL Server on purpose: relational, transactional, moderate scale.

```csharp
// SQL: one atomic transaction across rows and tables
await using var tx = await db.Database.BeginTransactionAsync(ct);
ledger.Debit(from, amount); ledger.Credit(to, amount);
await db.SaveChangesAsync(ct);
await tx.CommitAsync(ct);
```

**Trap:** *"Will SQL Server not fall over at 1 million rows per second?"* → "A single node, yes. At that point I partition or shard by key, or move that specific workload, for example events, to a store built for it, while keeping the ledger in SQL."

**More:** [11_SQL-vs-NoSQL](../../02_Database/11_SQL-vs-NoSQL.md) (sections 1, 3, 5, 6 decision rules and polyglot persistence), [19_CAP-Theorem](../../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md). Code: [EcDbContext.cs](../../../../CoreApplication/EC.Persistance/EcDbContext.cs) (relational case model).

---

## 5. Document vs key-value vs wide-column vs graph: one use case each.

**Say it:**
"Key-value: sessions, caches, rate-limit counters, feature flags. A simple get and put by key with very low latency, Redis or the basic DynamoDB model. Document: product catalogs, user profiles, content. The whole object with nested data is stored as one JSON document, so one read returns it, MongoDB or Cosmos DB. Wide-column: huge write-heavy time-series data, logs, IoT readings, chat message history, partitioned by a key with sorted rows inside, Cassandra or HBase. Graph: when the relationships are the question: who is connected to whom, friends of friends, recommendations, fraud rings, Neo4j. And separately, files go to object storage like S3 or Azure Blob. That is not a database, it is for whole files by key."

**Why it's true:**
- Document: model for the read. Embed data that is read together, reference data that changes independently or grows without bound. Avoid unbounded arrays inside a document.
- Wide-column: you design a table per query, with a partition key and clustering order. Great at writes, poor at ad-hoc queries.
- Graph: a multi-hop query that needs many self-joins in SQL is one traversal in a graph DB. For simple one-hop relationships SQL is fine.
- The match depends on the access pattern, not on the data type.

```csharp
// key-value
await redis.StringSetAsync($"session:{id}", json, TimeSpan.FromMinutes(30));
// document (Cosmos): one read returns the order with its items
var order = (await container.ReadItemAsync<Order>(id, new PartitionKey(customerId))).Resource;
```

**Trap:** *"Is S3 a key-value NoSQL store?"* → "It is object storage. No queries, you get, put and delete whole objects by key. I store the key in the database."

**More:** [11_SQL-vs-NoSQL](../../02_Database/11_SQL-vs-NoSQL.md) (section 3, the 4 NoSQL types), [16_Object-Storage](../../02_Database/16_Object-Storage.md), [8_Redis-Basics-And-Cache-Aside](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md).

---

## 6. How does the partition key choice differ between DynamoDB / Cosmos DB and SQL sharding?

**Say it:**
"In DynamoDB and Cosmos DB the partition key is mandatory and central. It is chosen when I create the table or container, the service hashes it for placement, and every efficient query must include it. A query without the key becomes a cross-partition fan-out: slow and expensive. The service manages splitting and moving partitions for me, but I own the consequences of a bad key: a hot partition throttles even if total capacity is fine. In SQL Server sharding, I build it myself: choose the shard key, build the routing layer or use elastic database tools, and handle cross-shard queries, transactions and resharding. In a single SQL database I have no partition key concern at all, because secondary indexes and joins give me any access path. So the key choice in NoSQL is a one-time hard design decision driven by access pattern, with limited ability to change it, while in SQL I start without it and add sharding only if I have to."

**Why it's true:**
- Good key: high cardinality, even traffic, used in most queries. Bad: country, status, or date for writes, which creates a hot partition.
- Limits exist per partition. Cosmos DB has a logical partition size cap of 20 GB and per-partition throughput limits; DynamoDB has per-partition throughput limits (*verify current numbers*). Hot keys hit these first.
- Fixes for hot keys: composite key, add a suffix (write sharding), or move to a different attribute. See hot key in Redis.
- Changing the key later usually means creating a new container and migrating the data.
- Cosmos hierarchical partition keys are an option for large tenants *verify availability*.

```csharp
// Cosmos: choose the key from the main access pattern
var props = new ContainerProperties("Orders", "/customerId");
var container = (await db.CreateContainerIfNotExistsAsync(props, throughput: 4000)).Container;
var q = new QueryRequestOptions { PartitionKey = new PartitionKey(customerId) }; // single-partition query
```

**Trap:** *"Can I just query by orderId when the key is customerId?"* → "It works but fans out to all partitions. Either add a lookup item or a secondary index, or accept the cost."

**More:** [11_SQL-vs-NoSQL](../../02_Database/11_SQL-vs-NoSQL.md) (section 4), [16_Database-Sharding](../../02_Database/16_Database-Sharding.md), [16_Database-Sharding-CrossShardReads](../../02_Database/16_Database-Sharding-CrossShardReads.md), [18_Consistent-Hashing](../../02_Database/18_Consistent-Hashing.md).

---

## 7. You migrated a table from `int identity` to `Guid`. What happens to index fragmentation and performance, and what would you use instead?

**Say it:**
"If the Guid is random, like `Guid.NewGuid()`, and it is the clustered primary key, inserts land at random places in the B-tree. SQL Server has to split pages to make room, so I get a lot of page splits, fragmentation around 90 percent or more, lower page density, more I/O and a bigger buffer pool footprint. The Guid is 16 bytes instead of 4, and the clustered key is copied into every non-clustered index, so all indexes grow too. Write throughput and cache efficiency drop. Instead I would use a sequential key. Options: `NEWSEQUENTIALID()` as the column default, or EF Core's sequential Guid generator, which is built for SQL Server ordering. Or I keep a `bigint` identity or sequence clustered key for the physical order and expose a Guid as a public id with a unique non-clustered index. If I need app-generated ids without coordination, a Snowflake style bigint. Rebuild with an appropriate fill factor and monitor fragmentation if I am stuck with random Guids."

**Why it's true:**
- SQL Server orders `uniqueidentifier` by comparing the last 6 bytes first. So a UUID v7, whose timestamp is in the first bytes, is not sequential in SQL Server. `Guid.CreateVersion7()` is great in many databases but do not assume it fixes fragmentation on SQL Server. EF Core's SQL Server generator arranges bytes for SQL Server ordering. *Verify the exact default generator behavior for your EF Core version (EF Core 9 changed some Guid generation).*
- Page splits also bloat the transaction log.
- Separating the clustered key from the public id is a common pattern: the clustered key is narrow, increasing and unique, and the Guid solves guessability and id-before-insert.
- Measure before and after: `sys.dm_db_index_physical_stats` for fragmentation, and insert throughput under load.
- In this repo, `Case.cs` assigns `Guid.NewGuid()` in the domain, which gives the id before save but is random. If it is the clustered key at volume, I would switch to a sequential approach.

```sql
-- check fragmentation
SELECT i.name, ps.avg_fragmentation_in_percent, ps.page_count
FROM sys.dm_db_index_physical_stats(DB_ID(), OBJECT_ID('dbo.Cases'), NULL, NULL, 'LIMITED') ps
JOIN sys.indexes i ON i.object_id = ps.object_id AND i.index_id = ps.index_id;
```

```csharp
// narrow clustered key + public Guid
modelBuilder.Entity<Case>(b =>
{
    b.HasKey(x => x.Id);                                  // bigint identity, clustered
    b.Property(x => x.PublicId).HasDefaultValueSql("NEWSEQUENTIALID()");
    b.HasIndex(x => x.PublicId).IsUnique();
});
```

**Trap:** *"Is a Guid primary key always bad?"* → "No. It is fine at low write volume, or non-clustered. It hurts when it is the random clustered key on a write-heavy table."

**More:** [12_Unique-ID-Generation](../../02_Database/12_Unique-ID-Generation.md) (sections 2, 3, 7), [1_Clustered-vs-NonClustered-Index](../../02_Database/1_Clustered-vs-NonClustered-Index.md). Code: [Case.cs](../../../../CoreApplication/EC.Domain/Case.cs) (`Guid.NewGuid()` in the domain).

---

## 8. Auto-increment, UUID v4, ULID, Snowflake: compare on ordering, size, collisions and index behavior.

**Say it:**
"Auto-increment: 4 or 8 bytes, strictly increasing within one database, so great index behavior, but it needs one coordinator, is guessable, and is unknown until insert. UUID v4: 16 bytes, fully random, no coordination, collision chance negligible, but random order means page splits on a clustered key. ULID: 16 bytes, 48 bit timestamp plus 80 bits random, sortable, written as a 26 character string, so roughly time-ordered inserts and no coordination. Snowflake: 8 bytes, 41 bit timestamp plus 10 bit machine id plus 12 bit sequence, so up to 4,096 ids per millisecond per machine, time-sorted, small, but I need to assign unique machine ids and handle clock problems. UUID v7 is similar to ULID in the standard UUID format. For SQL Server specifically I remember the Guid sorting caveat. My pick: Snowflake or a bigint sequence for internal keys, v7 or ULID where I want coordination-free ids, and never random v4 as a clustered key."

**Why it's true:**

| | Size | Ordered | Coordination | Collision risk | Clustered index |
|---|---|---|---|---|---|
| Auto-increment | 4 or 8 B | Yes | Yes (one DB) | None (one writer) | Best |
| UUID v4 | 16 B | No | No | Negligible | Bad (splits) |
| ULID / UUID v7 | 16 B | By time (ms) | No | Negligible | Good, but see SQL Server Guid order |
| Snowflake | 8 B | By time | Machine id | None if ids unique and clock ok | Good |

- Ids within the same millisecond: ULID can be monotonic with extra logic, v7 implementations vary.
- 41 bits of milliseconds is about 69 years from your custom epoch.
- Storage matters: 16 byte keys make every non-clustered index bigger.
- Time-sortable ids leak creation time. Fine usually, a privacy note for sensitive systems.

```csharp
var v7 = Guid.CreateVersion7();     // .NET 9+, time-ordered
var v4 = Guid.NewGuid();            // random
// Snowflake: (timestamp << 22) | (machineId << 12) | sequence
```

**Trap:** *"Which one do you pick for a new service?"* → "Depends on the store. SQL Server with a single DB: a bigint identity or sequence. Multi-writer or sharded: Snowflake style. Public ids: a separate random token."

**More:** [12_Unique-ID-Generation](../../02_Database/12_Unique-ID-Generation.md) (sections 3 to 6, comparison table).

---

## 9. How does a Snowflake-style id generator behave when the clock moves backwards?

**Say it:**
"It is the main risk of the design. The id contains the timestamp, so if the clock goes back, for example after an NTP correction or a VM migration, the generator could produce a timestamp and sequence it already used, which is a duplicate id. A correct implementation remembers the last timestamp it used and checks. If the current time is less than the last timestamp, it must not generate. For a small drift, a few milliseconds, it waits until the clock catches up. For a larger jump, it fails fast with an error and raises an alert, or switches to the last timestamp and keeps incrementing the sequence for a bounded time. Also in a multi-instance setup, make sure machine ids are unique, for example by leasing from a coordinator or from the instance's registration, otherwise duplicates come from there. Use NTP slewing rather than stepping the clock, and use a monotonic reading where possible."

**Why it's true:**
- Same-millisecond overflow: if the 12 bit sequence wraps within one millisecond, wait for the next millisecond. The notes' sketch leaves this as a comment.
- If the process restarts and the clock is behind the last id issued before the crash, you can duplicate. Persist the last timestamp, or wait a safe interval on startup.
- Leap seconds and VM pauses also cause jumps.
- Clock skew between machines only makes order approximate. It does not cause duplicates, because the machine id differs.

```csharp
public long NextId()
{
    lock (_lock)
    {
        var ts = Now();
        if (ts < _lastTs)
        {
            var drift = _lastTs - ts;
            if (drift > 5) throw new InvalidOperationException($"Clock moved back {drift} ms");
            Thread.Sleep((int)drift);                 // small drift: wait it out
            ts = Now();
        }
        if (ts == _lastTs)
        {
            _seq = (_seq + 1) & 4095;
            if (_seq == 0) ts = WaitNextMillis(_lastTs);   // sequence exhausted in this ms
        }
        else _seq = 0;
        _lastTs = ts;
        return ((ts - Epoch) << 22) | (_machineId << 12) | _seq;
    }
}
```

**Trap:** *"Why not just ignore it, it is rare?"* → "A duplicate primary key in production is a hard failure, and the cause is intermittent and hard to find. The check costs almost nothing."

**More:** [12_Unique-ID-Generation](../../02_Database/12_Unique-ID-Generation.md) (section 4, clock problems and the code sketch).

---

## 10. 🧠 How would you generate unique, non-guessable, short ids (like a URL shortener)?

**Say it:**
"Three requirements pull in different directions: unique, short and non-guessable. First the length. Base62 with 7 characters gives about 3.5 trillion combinations, which is plenty for billions of urls, and 6 characters gives 56 billion. Option one: generate random 7 character codes from a cryptographic random source, insert with a unique constraint, and retry on collision. It is non-guessable and needs no coordination, and collisions are rare until the space fills up. Option two: use a counter or Snowflake id for uniqueness, and encode it in base62. It is collision free but sequential, so guessable. To fix that, I scramble the number with a reversible permutation, like a Feistel cipher or Sqids with a secret alphabet, so ids look random but stay unique and decodable. I say plainly that obfuscation is not security: it stops casual enumeration, but real access control must not depend on hiding the id. Add a rate limit, and for private links use long random tokens."

**Why it's true:**
- Collision math (birthday problem): with random 7-char codes, the chance of a collision for the next insert is about n divided by 3.5 trillion. At 1 billion stored urls that is about 0.03 percent per insert, so I need the retry loop. Plan the length with headroom.
- Counter approach at scale: a ticket server or range allocation hands each app instance a block of ids, so no coordination per request. The ticket server is a single point of failure unless made HA.
- Use `RandomNumberGenerator`, not `Random`, for unguessable values.
- Custom aliases from users need a uniqueness check and a reserved word list.
- 301 vs 302: 301 is cached by browsers, which reduces load but loses click analytics.

```csharp
static readonly char[] Alphabet = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz".ToCharArray();

public static string RandomCode(int length = 7)
{
    var chars = new char[length];
    for (int i = 0; i < length; i++)
        chars[i] = Alphabet[RandomNumberGenerator.GetInt32(Alphabet.Length)];   // CSPRNG, uniform
    return new string(chars);
}

// insert with retry; the unique index is the real guard
for (var attempt = 0; attempt < 5; attempt++)
{
    db.ShortUrls.Add(new ShortUrl(RandomCode(), longUrl));
    try { await db.SaveChangesAsync(ct); return; }
    catch (DbUpdateException ex) when (ex.InnerException is SqlException { Number: 2601 or 2627 }) { db.ChangeTracker.Clear(); }
}
```

**Trap:** *"Hash the url with MD5 and take 7 chars?"* → "Different urls can collide, and the same url always gives the same code. It works with collision handling, but random plus a unique constraint is simpler."

**More:** [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md) (worked URL shortener: key length, cache, 301 vs 302), [12_Unique-ID-Generation](../../02_Database/12_Unique-ID-Generation.md) (sections 1, 4, 5, ticket server), [01_Broken-Access-Control](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md) (guessable ids and IDOR).

---

### Quick recall
Estimate: DAU times requests divided by 100,000 is average QPS, times 3 is peak, storage is rows per day times size times 365 times 1.5 times replicas, bandwidth is peak QPS times response size, then say what it means. Servers come from peak QPS over per-instance QPS with headroom, shards come from write volume and size, not read QPS. Latency ladder: memory 100 ns, SSD 100 µs, same-DC 0.5 ms, cross-region 100 ms or more. SQL by default, NoSQL for scale or access-pattern needs, SQL for money even at scale. Key-value, document, wide-column, graph, plus blob for files. NoSQL partition key is a mandatory design decision, SQL sharding is DIY. Random Guid clustered key means page splits and wide indexes, use a sequential key or narrow bigint clustered key. Snowflake clock going back: remember last timestamp, wait or fail. Short ids: random base62 with a unique index and retry, or a scrambled counter, obfuscation is not security.

Next: Topic 17, Real-Time: Polling, SSE, WebSockets.
