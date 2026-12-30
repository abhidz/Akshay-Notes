# 04. Caching (Redis): Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 4)
Notes: [8_Redis-Basics-And-Cache-Aside](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md), [5_Redis-Caching](../../03_Caching-And-CDN/5_Redis-Caching.md), [9_Redis-Cache-Stampede](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md), [10_Redis-Eviction-HotKey-BigKey](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** your own notes and code that show the idea.

**What your repo really has (so you only claim what is true)**
- Cache-aside through a MediatR pipeline behavior: [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs). Any query marked `ICachedQuery` is cached. Hit returns, miss calls `next()` then stores. Null (not found) is not cached. Any Redis error is logged and treated as a miss.
- `GetCaseByIdQuery`: key `case:{Id}`, TTL 5 minutes, hard-coded (there is a TODO to move it to config).
- Redis wired with `AbortOnConnectFail = false`, `ConnectTimeout = 1000`, `AsyncTimeout = 500`, `InstanceName = "ec:"`, in [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs).
- Redis in Compose: `redis:7-alpine`, `maxmemory 128mb`, `allkeys-lru`, in [docker-compose.yml](../../../../CoreApplication/docker-compose.yml).
- **Not in the repo:** invalidation on write (there is no delete-after-update yet, only TTL), stampede protection, TTL jitter, L1 cache, penetration protection. Those are described in your notes. So say "I know the fix and have it written up", not "I run it".

---

## 1. 🔥 Design the cache for a "get product by id" endpoint with 50k req/sec. What is the key, TTL, and invalidation story?

**Say it:**
"I start with numbers. 50k requests a second is too much to send to the database, so I cache. Key: `product:v1:{id}`. The version prefix lets me change the cached shape without a flush. Value: a small JSON DTO of a few KB, not the entity. TTL: a base of about 10 minutes plus random jitter of 10 to 20 percent, so keys do not expire together. Pattern: cache-aside. On a miss one request rebuilds the value, with single-flight so a hot product does not stampede the database. Invalidation: when a product changes, I commit the DB first, then delete the key. The TTL is the safety net for when that delete fails. At 50k a second I also add a small in-process L1 cache with a TTL of a few seconds in front of Redis, because the top few products take most of the traffic and I do not want one Redis node as the bottleneck. I measure hit ratio, p99 latency, and DB queries per second, and I target a hit ratio above 95 percent."

**Why it's true:**
- Rough maths: 50k rps x 2 KB is about 100 MB/s on the network. One Redis node can do very roughly 100k simple ops per second (depends on hardware and pipelining, so measure). With L1 absorbing hot keys, Redis sees a fraction.
- DB side: at 95% hit ratio, the DB sees 2,500 rps for misses. At 99%, 500 rps. Hit ratio matters more than raw Redis speed.
- Delete, not update: the next read rebuilds from the source of truth, so two writers cannot leave an older value behind.
- DB commit first, then delete. Otherwise a reader can re-cache the old value between your delete and your commit.
- Keys: stable, deterministic, include tenant or locale if the response differs by them. Never include random data.
- Price and stock: if they change often, either keep them out of the cached product blob, or give them a short TTL.

```csharp
public async Task<ProductDto?> GetAsync(int id, CancellationToken ct)
{
    var key = $"product:v1:{id}";
    var cached = await _db.StringGetAsync(key);
    if (cached.HasValue) return JsonSerializer.Deserialize<ProductDto>((string)cached!);

    var dto = await _readService.GetByIdAsync(id, ct);          // AsNoTracking + Select
    if (dto is null) return null;                                // negative caching: see Q9

    var ttl = TimeSpan.FromMinutes(10) + TimeSpan.FromSeconds(Random.Shared.Next(0, 120));   // jitter
    await _db.StringSetAsync(key, JsonSerializer.Serialize(dto), ttl);
    return dto;
}

// on update: commit first, then delete
await _unitOfWork.SaveChangesAsync(ct);
await _db.KeyDeleteAsync($"product:v1:{id}");
```

**Trap:** *"What is your cache hit ratio target and what do you do if it drops?"* → "Above 95 percent. If it drops I check eviction counts, TTLs that are too short, a key explosion, or a deploy that changed the key format."

**More:** [8_Redis-Basics-And-Cache-Aside.md, section 3 (read, write, order of delete)](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [5_Redis-Caching.md, sections 4 to 6](../../03_Caching-And-CDN/5_Redis-Caching.md) · [CachingBehavior.cs (your cache-aside)](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) · [GetCaseByIdQuery.cs (key + TTL)](../../../../CoreApplication/EC.Application/Case/Get/GetCaseByIdQuery.cs) · [ApplicationRegistration.cs (AddOpenBehavior)](../../../../CoreApplication/EC.Application/Registration/ApplicationRegistration.cs)

---

## 2. 🔥 A popular key expires and the database falls over. What happened and how do you prevent it?

**Say it:**
"That is a cache stampede, also called a dogpile. A hot key expires. For the 200 ms or so it takes to rebuild, thousands of requests all see a miss and all run the same query. With 5,000 requests a second and a 200 ms query, that is about 1,000 identical queries at once on a database that normally sees one. It slows down, the rebuild takes longer, more requests miss, and it spirals. I prevent it in layers. One: single-flight, only one request rebuilds the value, the others wait and then read it, and I re-check the cache inside the lock. In one process I use a per-key semaphore; across instances a Redis lock with `SET NX` and an expiry, or just accept one query per instance. Two: early refresh, refresh the key a little before it expires and keep serving the old value, so a hot key is never empty. Three: TTL jitter so many keys do not expire together, which is the avalanche case. And `HybridCache` in .NET gives stampede protection built in."

**Why it's true:**
- Also happens when Redis restarts or is flushed, and on a cold start after deploy. Pre-warm hot keys if you can.
- Per-process lock: 3 instances means up to 3 DB queries, which is usually fine. Exactly one needs a distributed lock, with its own failure modes (lock holder dies, so use an expiry and a wait timeout).
- Early refresh needs a hard TTL as backstop, in case the background refresh fails.
- Add a DB-side guard too: bulkhead or a connection limit on the rebuild path, so a miss storm cannot take all connections.
- `LockTakeAsync` is the simple Redis lock primitive in StackExchange.Redis. A simple lock is not a perfect distributed lock, so never use it for correctness, only for load protection.

```csharp
private static readonly ConcurrentDictionary<string, SemaphoreSlim> Locks = new();

public async Task<T> GetOrLoadAsync<T>(string key, Func<Task<T>> load, TimeSpan ttl)
{
    var hit = await _db.StringGetAsync(key);
    if (hit.HasValue) return JsonSerializer.Deserialize<T>((string)hit!)!;

    var gate = Locks.GetOrAdd(key, _ => new SemaphoreSlim(1, 1));
    await gate.WaitAsync();
    try
    {
        hit = await _db.StringGetAsync(key);                       // check AGAIN inside the lock
        if (hit.HasValue) return JsonSerializer.Deserialize<T>((string)hit!)!;

        var value = await load();
        await _db.StringSetAsync(key, JsonSerializer.Serialize(value), ttl);
        return value;
    }
    finally { gate.Release(); }
}
```

**Trap:** *"Your lock holder crashes. What happens to the waiters?"* → "They wait until a timeout and then fall through to the DB or serve stale. The lock has an expiry so it can never block forever."

**More:** [9_Redis-Cache-Stampede.md, sections 1 to 4 (problem, lock, jitter, early refresh)](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md) · [5_Redis-Caching.md, section 6 (HybridCache)](../../03_Caching-And-CDN/5_Redis-Caching.md) · [CachingBehavior.cs (note: no single-flight yet)](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) · [35_Bulkhead-Isolation.md](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md)

---

## 3. Cache-aside vs write-through vs write-behind: where have you used each and what went wrong?

**Say it:**
"Cache-aside is my default and the one I have built: the app reads the cache, on a miss reads the DB and fills the cache, and on a write updates the DB and deletes the key. It is simple and the cache only holds what is actually read. What goes wrong: stale data if the delete fails, and a miss spike after expiry. Write-through writes to the cache and the DB together on every write, so the cache is always warm and consistent with the DB, but every write is slower, and you cache things nobody reads. Write-behind writes to the cache first and flushes to the DB later in batches. Writes are very fast, but you can lose data if the cache dies before the flush, and the DB is stale, so I would only use it for data I can afford to lose a little of, like counters or view counts. For business records I stay with cache-aside."

**Why it's true:**
- In your demo the cache-aside is a MediatR behavior, so any query can opt in with a marker interface.
- Write-through needs a cache layer that knows how to write the DB (a library or product feature). Redis does not do it by itself.
- Write-behind failure modes: lost writes, ordering problems, retries and duplicates on flush, hard to debug. If you need it, flush through a durable queue, not memory.
- Another choice is refresh-ahead (early refresh) for known hot keys.
- Be honest in the interview: say which one you actually shipped. Do not invent a write-behind story.

| Pattern | Read | Write | Risk |
|---|---|---|---|
| Cache-aside | App fills on miss | DB, then delete key | Stale on failed delete, miss spike |
| Write-through | Always warm | Cache + DB together | Slower writes, unused data cached |
| Write-behind | Always warm | Cache now, DB later | Data loss, DB stale, ordering |

**Trap:** *"Write to the DB then update the cache instead of deleting. Why not?"* → "Two concurrent writers can finish in a different order in the cache than in the DB and leave an older value cached. Delete is safer, the next read rebuilds from the truth."

**More:** [8_Redis-Basics-And-Cache-Aside.md, section 3 (why delete, why DB first)](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [5_Redis-Caching.md, section 4](../../03_Caching-And-CDN/5_Redis-Caching.md) · [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs)

---

## 4. How do you keep cache and database consistent when two services update the same entity?

**Say it:**
"First I try not to be in that situation: one service should own the entity and its cache key, and others ask it through its API or an event. If two services really do write the same data, I accept that cache and DB are eventually consistent and design for it. Every writer, after it commits, either deletes the key or publishes an event that tells the owner of the cache to invalidate. I use the outbox pattern so the invalidation event is not lost if the process crashes after the DB commit. The TTL is the safety net for any missed event. For stricter needs I put a version or a rowversion in the cached value and only overwrite if the new version is higher, using a small Lua script or compare logic. And for data that must be exact, such as balances, I do not cache it at all."

**Why it's true:**
- The classic race: reader loads old value from the DB, writer commits and deletes the key, reader then writes the old value into the cache. Old value stays until TTL. Small window, so TTL stays as backstop. Delayed double delete (delete again after a short wait) narrows it further, at the price of some complexity.
- Delete failure: if the Redis delete throws after the commit, the stale value lives until TTL. Retry from an outbox or queue instead of swallowing the error.
- Your stack already has the pieces: MassTransit EF outbox in `CoreApplication` to publish reliably in the same transaction as the DB change. An invalidation consumer in each service that caches the entity can delete the key.
- Versioned values give you "never go backwards" without locks.

```csharp
// Consumer in the service that owns the cache
public class CaseChangedConsumer : IConsumer<CaseChangedEvent>
{
    private readonly IDistributedCache _cache;
    public CaseChangedConsumer(IDistributedCache cache) => _cache = cache;

    public Task Consume(ConsumeContext<CaseChangedEvent> ctx)
        => _cache.RemoveAsync($"case:{ctx.Message.CaseId}", ctx.CancellationToken);   // idempotent: safe on redelivery
}
```

**Trap:** *"Why not wrap the DB write and the Redis delete in one transaction?"* → "There is no transaction across them. That is why I use outbox plus an idempotent consumer, and a TTL as the safety net."

**More:** [8_Redis-Basics-And-Cache-Aside.md, TTL safety net table and race table](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [14_2PC-vs-Saga.md](../../07_Messaging/14_2PC-vs-Saga.md) · [Messaging notes folder (outbox, inbox)](../../07_Messaging/) · [CaseCreatedDomainEventHandler.cs (publish through MassTransit outbox)](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs) · [Persistance ServiceRegistration.cs (AddEntityFrameworkOutbox)](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs)

---

## 5. One Redis key gets 80% of traffic and one shard is melting. What do you do?

**Say it:**
"That is a hot key. In Redis Cluster a key maps to one slot and one node, so adding nodes does not help, the same node still takes all that traffic and the other keys on it suffer too. First I confirm it: `redis-cli --hotkeys` works only with an LFU policy, or I watch per-node CPU and the `MONITOR` or `INFO commandstats` sparingly, and look at network per node. Fixes, cheapest first. One: an in-process L1 cache in front of Redis with a TTL of a second or a few, so most reads never leave the app. `HybridCache` does that. Two: replicate the key under several names, `product:iphone:1` to `:N`, and read a random one, so copies land on different nodes. Three: read from replicas of the owning node. Four: reduce the value size, because a bigger value means more bytes per read. The cost of L1 is a short staleness window, so I pick the TTL based on how stale the business can accept."

**Why it's true:**
- Redis runs commands on one thread per node, so a single hot key saturates one core.
- Key to node: `CRC16(key) % 16384` slots. Different keys spread, one key does not.
- Replicated copies need all copies updated or deleted on a write. So write cost goes up by N, and you only do this for a few known keys.
- Flash sale case: pre-warm the key, set L1 for 1 to 5 seconds, and protect the DB with single-flight.
- Hot key vs stampede: hot key means the key is present and Redis is flooded. Stampede means the key is missing and the DB is flooded. They can happen together.

```csharp
// HybridCache: L1 (memory) + L2 (Redis) with built-in stampede protection (.NET 9 era; verify package/version for your target)
var product = await hybrid.GetOrCreateAsync(
    $"product:v1:{id}",
    async ct => await readService.GetByIdAsync(id, ct),
    new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(10),
        LocalCacheExpiration = TimeSpan.FromSeconds(5)
    },
    cancellationToken: ct);

// Reading from a replica of the owning node (cluster/replicated setups)
var v = await db.StringGetAsync(key, CommandFlags.PreferReplica);
```

**Trap:** *"With L1 on each of 20 instances, how do you invalidate it on update?"* → "I cannot instantly. L1 TTL bounds the staleness. If that is too long, I broadcast an invalidation message over Redis pub/sub or the message bus so every instance drops its local copy."

**More:** [10_Redis-Eviction-HotKey-BigKey.md, section 2 (hot key)](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) · [5_Redis-Caching.md, section 6 (L1 + L2)](../../03_Caching-And-CDN/5_Redis-Caching.md)

---

## 6. Redis memory is full. What does it do, and what should your eviction policy be?

**Say it:**
"It depends on `maxmemory-policy`. With `noeviction`, Redis rejects writes that need more memory and returns an OOM error, while reads still work. With an eviction policy, Redis removes keys to make room. For a pure cache I use `allkeys-lru`, or `allkeys-lfu` if some keys are much hotter than others. For a cache plus data I must not lose, I use a `volatile-*` policy so only keys with a TTL are evicted. The gotcha is that `volatile` policies cannot evict a key that has no TTL, so if I forget a TTL on everything, Redis behaves like `noeviction` and starts failing. For a pure cache an evicted key is just a miss, so the app must treat that as normal. I watch used memory, evicted keys, hit ratio and fragmentation. A constant high eviction rate means the cache is too small or I am caching junk, such as big or rarely reused keys."

**Why it's true:**
- Your Compose has `maxmemory 128mb` and `allkeys-lru`, which is right for a pure cache.
- Redis LRU and LFU are approximated by sampling, not exact. That is by design for speed.
- `maxmemory` must be below the machine memory, leaving headroom for replication buffers, fragmentation and persistence fork copy-on-write.
- Do not mix a cache and a durable store (queues, locks, sessions you must keep) in one Redis with `allkeys-*`. Use separate instances so eviction cannot delete the wrong thing.
- Metrics from `INFO`: `used_memory`, `evicted_keys`, `keyspace_hits` and `keyspace_misses`, `mem_fragmentation_ratio`.

```bash
# redis.conf or compose command
redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru
```

```csharp
// Always set a TTL, or volatile-* policies cannot evict it
await _db.StringSetAsync(key, json, TimeSpan.FromMinutes(5));
```

**Trap:** *"You store distributed locks and cache in the same Redis with allkeys-lru. What can go wrong?"* → "Eviction can delete a lock key, so two workers think they hold it. I keep locks and cache on separate instances or use a policy that never evicts them."

**More:** [10_Redis-Eviction-HotKey-BigKey.md, section 1 (policies and gotcha)](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) · [docker-compose.yml (redis service)](../../../../CoreApplication/docker-compose.yml)

---

## 7. Someone caches a 5 MB object per user. What problems do you foresee?

**Say it:**
"Several, and they stack. Memory: 100,000 active users at 5 MB is 500 GB, far more than the cache holds, so eviction will churn and the hit ratio collapses. Latency: Redis is single-threaded per node, so moving a 5 MB value blocks that node, and tiny requests queue behind it, which is the big-key problem. Network: every read pulls 5 MB across the wire, and the app has to deserialize it, which burns CPU and creates large object heap allocations in .NET, and that hurts GC. Deletes and expiry of a big key can block the server too. So I would not accept that design. I ask what part is really needed. Usually the answer is split it into small keys, cache a page or a list of IDs, store only the fields the screen needs, use a Redis hash, compress if it must stay large, and use `UNLINK` instead of `DEL`. I keep values in KBs, not MBs."

**Why it's true:**
- Over about 85,000 bytes a .NET byte array or string lands on the large object heap, which is only collected with gen 2. Big payloads per request mean pressure on gen 2.
- Replication and persistence also suffer: a big key means big replication traffic and a longer fork or snapshot.
- Cluster balance suffers: one big key makes one node heavier than the others.
- Measure with `redis-cli --bigkeys` and `MEMORY USAGE key` in a safe environment, not blindly on production.
- Per-user means the key count grows with users, so also think about TTL so inactive users disappear.

```csharp
// Instead of one 5 MB blob per user, cache small slices
await _db.StringSetAsync($"user:{id}:profile:v1", Serialize(profileDto), TimeSpan.FromMinutes(15));
await _db.StringSetAsync($"user:{id}:orders:page:1", Serialize(firstPageOf20), TimeSpan.FromMinutes(2));

// Hash for fields read separately
await _db.HashSetAsync($"user:{id}", new HashEntry[] { new("tier", "gold"), new("lang", "en") });
var tier = await _db.HashGetAsync($"user:{id}", "tier");

// Free memory in the background
await _db.ExecuteAsync("UNLINK", key);
```

**Trap:** *"Compression fixes it, right?"* → "It cuts bytes but costs CPU on every read and write, and does not remove the single-thread blocking from one large value. It is a mitigation, not the design."

**More:** [10_Redis-Eviction-HotKey-BigKey.md, section 3 (big keys)](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) · [7_Pagination-Offset-vs-Keyset.md](../../02_Database/7_Pagination-Offset-vs-Keyset.md)

---

## 8. 🧠 What should never be cached?

**Say it:**
"I decide by asking what a stale or leaked answer costs. Never cache data that must be exact at the moment of the decision: account balances, stock at checkout, anything used for a payment or an authorization decision, and anything a write depends on. Never cache secrets or sensitive personal data in a shared cache without strong controls and encryption. Never cache per-user responses under a shared key, because one user can see another user's data. That is a real data leak, for example a response cache without the user or tenant in the key. Be careful with errors: do not cache a failure for a long time, or one blip becomes a long outage. And do not cache things that are already cheap to read, because the cache then only adds a hop and a way to be wrong. If I do cache something borderline, I use a very short TTL and make the business accept the staleness."

**Why it's true:**
- The biggest real incidents come from keys missing tenant, user or locale. Include everything that changes the response in the key, or vary on it.
- Authorization: caching "is this user allowed" is dangerous if permissions change. If I must, use a short TTL and invalidate on role change.
- Tokens and secrets: if cached, keep TTL short and below the token's own life. Access control on Redis (auth, TLS, private network) is mandatory anyway.
- Idempotency of the answer: caching a "not found" or a transient error for too long hides data that appears later (see penetration, Q9).
- Your own rule, from your notes: not-found is not cached, and stock at checkout or balances are not cached.

**Trap:** *"The product page is cached for 5 minutes but the price changed. Is that a bug?"* → "Display price can be a few minutes stale if the business accepts it, but the checkout must re-read the real price from the DB. Cache for display, verify for decision."

**More:** [5_Redis-Caching.md, section 7 (do not cache)](../../03_Caching-And-CDN/5_Redis-Caching.md) · [8_Redis-Basics-And-Cache-Aside.md, section 3 (practical rules)](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [Security Basics notes folder](../../05_Auth-And-Security/Security-Basics/) · [CachingBehavior.cs (null not cached)](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs)

---

## 9. Cache penetration (requests for keys that do not exist): how do you handle it?

**Say it:**
"Penetration means requests for keys that are not in the cache and not in the database either, so every request goes through to the DB. Normal traffic is harmless, but an attacker or a buggy client can send a million random IDs and bypass the cache completely. I handle it in layers. First, validate input: an ID must match the format and range, so garbage never reaches the cache. Second, cache the negative result with a short TTL, like 30 to 60 seconds, using a special marker value, so repeated misses for the same ID are answered from the cache. Third, for large key spaces, a Bloom filter of valid IDs in front, so definitely-not-existing keys are rejected without touching the DB. Fourth, rate limit by client at the gateway. My current code does not cache not-found, on purpose, to keep it simple, so this is the first thing I would add if the endpoint is public."

**Why it's true:**
- Negative caching needs a short TTL, because the item might be created soon after. Delete the negative key when the item is created, if you can.
- Random IDs defeat negative caching, since each ID is new. That is why a Bloom filter or validation matters. A Bloom filter has false positives (lets a few non-existent keys through) but no false negatives, which is the right direction. Redis has a Bloom module (RedisBloom), or build one in memory (verify module availability on your managed Redis).
- Distinguish from stampede (one real key, many requests) and avalanche (many keys expire together).
- GUID IDs, like your Case IDs, are hard to guess, which already reduces random probing.

```csharp
private const string NotFound = "__null__";

var hit = await _db.StringGetAsync(key);
if (hit.HasValue)
    return hit == NotFound ? null : JsonSerializer.Deserialize<ProductDto>((string)hit!);

var dto = await _readService.GetByIdAsync(id, ct);
if (dto is null)
{
    await _db.StringSetAsync(key, NotFound, TimeSpan.FromSeconds(45));   // short negative TTL
    return null;
}
await _db.StringSetAsync(key, JsonSerializer.Serialize(dto), TimeSpan.FromMinutes(10));
return dto;
```

**Trap:** *"The user creates the item right after a negative entry was cached. What do they see?"* → "Not found for up to the negative TTL, unless the create path deletes the negative key. That is why I keep the TTL short and delete on create."

**More:** [8_Redis-Basics-And-Cache-Aside.md, section 3 (practical rules: do not cache not-found)](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [5_Redis-Caching.md, section 4](../../03_Caching-And-CDN/5_Redis-Caching.md) · [14_RateLimiting.md](../../04_APIs-And-Realtime/14_RateLimiting.md) · [CachingBehavior.cs (null response is skipped)](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) · [gateway rate limiter (Program.cs)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

---

## 10. Redis goes down entirely. Does your app go down? How should it behave?

**Say it:**
"It should not go down. The cache is an optimisation, the database is the source of truth. So a Redis failure must look like a cache miss and the request falls back to the DB. That needs three things. Short timeouts, so a dead Redis does not hang every request for seconds: connect and command timeouts of about a second or less. Catch and log the error, do not throw it to the user. And protect the DB, because when Redis dies, 100 percent of reads hit it at once. For that I use a circuit breaker so I stop trying Redis for a while, bulkheads or a concurrency limit on DB reads, and sometimes load shedding for low-priority endpoints. In my demo, `CachingBehavior` wraps both get and set in try and catch and treats any error as a miss, and the connection uses `AbortOnConnectFail = false` with a 1 second connect timeout and 500 ms async timeout, so the API starts and runs without Redis. What I have not built is the breaker, so with Redis down each request still waits up to 500 ms before falling back."

**Why it's true:**
- That behavior is verified in [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) and [Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs).
- Some features cannot degrade: distributed locks, rate limiting on Redis, sessions, Data Protection keys. Those need Redis HA (replicas and failover) or a different store, and a defined behavior (fail open or fail closed).
- Redis HA: primary plus replicas with Sentinel or a managed service with automatic failover, across zones. Failover takes seconds, and an async-replicated Redis can lose the last writes, acceptable for a cache.
- Warm-up after recovery: an empty Redis means a flood of misses, so use single-flight and jitter to avoid a second outage when it returns.
- Test it: stop the Redis container and run a load test. Check error rate, p99, and DB connections.

```csharp
// Breaker around cache calls so a dead Redis costs ~0 ms instead of 500 ms
var pipeline = new ResiliencePipelineBuilder()
    .AddCircuitBreaker(new CircuitBreakerStrategyOptions
    {
        FailureRatio = 0.5, MinimumThroughput = 10,
        SamplingDuration = TimeSpan.FromSeconds(10), BreakDuration = TimeSpan.FromSeconds(30)
    })
    .AddTimeout(TimeSpan.FromMilliseconds(200))
    .Build();

var json = await pipeline.ExecuteAsync(async ct => await _cache.GetStringAsync(key, ct), ct);
```

**Trap:** *"Redis is down, the DB handles 100% of reads and is overloaded. Now what?"* → "I shed load: serve cheaper or degraded responses, limit concurrency on DB reads, and rate limit. Better to fail some requests fast than let all of them time out."

**More:** [5_Redis-Caching.md, section 5 (fail-safe)](../../03_Caching-And-CDN/5_Redis-Caching.md) · [8_Redis-Basics-And-Cache-Aside.md, section 2 (cache is not the source of truth)](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) · [EC.Api Program.cs (Redis options)](../../../../CoreApplication/EC.Api/EC.Api/Program.cs) · [34_Circuit-Breaker.md](../../08_HTTP-Resilience/34_Circuit-Breaker.md) · [36_Fallback.md](../../08_HTTP-Resilience/36_Fallback.md) · [37_RateLimiter-LoadShedding-429.md](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md)

---

## 11. How do you cache a list or search result (not a single entity) and invalidate it correctly?

**Say it:**
"Lists are hard because one change can affect many cached results, and I cannot know which. So I pick the cheapest safe option. Option one: a short TTL, 30 to 60 seconds, and accept brief staleness. That is what I use for most lists and search. Option two: cache IDs only, a list of IDs per query, and fetch each entity from the entity cache. Then an entity change is picked up automatically, and only membership changes are stale. Option three: a version key. The list key includes a version number, like `cases:list:v{version}:status=open:page=1`. When anything relevant changes I increment the version, so all old list keys become unreachable and expire by TTL. That is cheap invalidation without scanning keys. I avoid `KEYS` and big wildcard deletes in production because they block Redis. And I only cache lists that are popular, such as the first page of the default view, not every filter combination."

**Why it's true:**
- Key explosion: filters x sort x page makes huge numbers of keys with low reuse, so hit ratio is poor. Cache only top combinations.
- `SCAN` is safe in a loop but slow for big keyspaces. Tag sets (a Redis set per tag holding member keys) work but need care on cleanup. Version keys are simpler.
- Deep pages are rarely hit again. Keyset pagination keys are cache-unfriendly, so cache only page 1 or the default view.
- Your note lists these options: short TTL, cache only IDs, version key, or do not cache lists. In your demo, the list query (`GetAll`) is not cached.
- For search, a real search engine (Elasticsearch or OpenSearch) is the better answer than caching SQL results.

```csharp
// Version-key invalidation
var version = (long)await _db.StringGetAsync("cases:list:ver");           // 0 if missing
var key = $"cases:list:v{version}:status={status}:page={page}";
// ... cache-aside on `key` with a 60 s TTL ...

// Any write that changes membership or ordering:
await _db.StringIncrementAsync("cases:list:ver");                          // all old list keys are now orphaned
```

**Trap:** *"The version key is a single hot key read on every list request. Problem?"* → "It is a tiny value so it is cheap, but it is one key. If it ever gets hot I put a short L1 cache on it, a second or two."

**More:** [5_Redis-Caching.md, section 4 (lists and options)](../../03_Caching-And-CDN/5_Redis-Caching.md) · [7_Pagination-Offset-vs-Keyset.md](../../02_Database/7_Pagination-Offset-vs-Keyset.md) · [17_Search.md](../../02_Database/17_Search.md) · [GetCustomerHandler.cs (list query through read service)](../../../../CoreApplication/EC.Application/Case/Get/GetCustomerHandler.cs)

---

## 12. Local in-memory cache vs distributed cache: how do you choose, and how do you combine them?

**Say it:**
"Local cache, `IMemoryCache`, is the fastest, nanoseconds to microseconds, no network and no serialization. But it is per instance, so with 3 replicas I have 3 caches that can disagree, each warms up on its own, and a restart loses it. Distributed cache, Redis, is shared, so all instances see the same data and invalidation is one place, but it costs a network hop of about a millisecond, serialization, and one more thing to run and fail. My rule: for small, rarely changing, tolerance-for-staleness data like reference lists and feature flags, local is enough. For shared data that must be reasonably consistent across instances, use Redis. For very hot data, combine them: L1 local with a short TTL of seconds in front of L2 Redis in front of the DB. That is what `HybridCache` gives in .NET, with stampede protection included. The cost is staleness up to the L1 TTL, so I pick the TTL from what the business accepts, and I can broadcast invalidations over pub/sub if I need it tighter."

**Why it's true:**
- Latency order: L1 memory (sub-microsecond to microseconds), Redis (about 0.5 to 2 ms in the same zone), DB (10 to 100 ms for a typical query). Numbers vary, measure yours.
- L1 memory is bounded: set a size limit and eviction on `MemoryCache`, or a busy service can run out of memory.
- Serialization cost is real at 50k rps. L1 skips it, which is another reason it helps hot paths.
- Failure behavior: when Redis is down, L1 still serves, which gives extra resilience.
- Your note says this combination is **not implemented** in the repo. Add it only when Redis is measurably hot.

```csharp
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConn);   // L2
builder.Services.AddHybridCache(o =>                                              // L1 + L2 (verify package/version)
{
    o.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(10),         // L2
        LocalCacheExpiration = TimeSpan.FromSeconds(10) // L1: your staleness budget
    };
});
```

**Trap:** *"An admin changes a feature flag. How long until all 20 instances see it with L1?"* → "Up to the L1 TTL. If that is too long for a flag, I use pub/sub or a message to clear L1 immediately, or I keep flags in a store with push updates instead."

**More:** [8_Redis-Basics-And-Cache-Aside.md, section 1 (why not IMemoryCache)](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) · [5_Redis-Caching.md, sections 2 and 6](../../03_Caching-And-CDN/5_Redis-Caching.md) · [10_Redis-Eviction-HotKey-BigKey.md, section 2 (HybridCache sample)](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) · [EC.Api Program.cs (AddStackExchangeRedisCache, the L2 today)](../../../../CoreApplication/EC.Api/EC.Api/Program.cs)

---

### Quick recall
Product endpoint: versioned key, small DTO, 10 min TTL plus jitter, cache-aside, DB commit then delete key, single-flight, short L1 for hot keys, track hit ratio. Stampede: single-flight with re-check, early refresh, jitter, HybridCache. Cache-aside default; write-through slower writes; write-behind can lose data. Two writers: one owner, outbox invalidation event, TTL safety net, versions. Hot key: L1, replicate key, read replicas. Full memory: `noeviction` errors, `allkeys-lru` for cache, volatile needs TTL. Big values: split, pages, hash, UNLINK. Never cache exact-at-decision data or shared-key per-user data. Penetration: validate, short negative cache, Bloom filter, rate limit. Redis down: miss, short timeouts, breaker, protect the DB. Lists: short TTL, IDs only, version key. Local vs Redis: combine as L1 plus L2.

Next: Topic 5, CQRS and Event Sourcing.
