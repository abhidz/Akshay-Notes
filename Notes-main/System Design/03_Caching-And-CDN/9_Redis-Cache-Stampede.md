# Redis: Cache Stampede and Fixes

Concept note (theory + interview prep). Follows [8_Redis-Basics-And-Cache-Aside.md](8_Redis-Basics-And-Cache-Aside.md).

---

## 1. Problem

`case:42` is a **hot key**: 5,000 requests/second, cached with a 5-minute TTL, DB query takes ~200 ms.
When the TTL expires the key disappears from Redis:

```
t = 0.000  key expires
t = 0.001  request 1 → miss → starts DB query (200 ms)
t = 0.002  request 2 → miss → starts the same DB query
t = 0.003  request 3 → miss → starts the same DB query
...
t = 0.200  ~1,000 requests all missed and are all querying the DB
```

0.2 s × 5,000 req/s = **1,000 identical queries**. This is a **cache stampede** (a.k.a. thundering herd, dogpile).

Why it hurts:
- DB normally sees ~1 query per 5 min for this key, suddenly **1,000 at once**.
- The DB slows, the refill takes longer, more requests miss → can spiral into an outage.
- 999 of the 1,000 queries compute the same answer (wasted).

When it happens:
- A **hot key's TTL expires**.
- Redis restarts or is flushed (all keys gone at once).
- A deploy starts with a cold cache.

## 2. Fix 1: Only one request rebuilds the cache (lock / single-flight)

```
key expires
request 1  → miss → takes the lock → queries DB (200 ms)
request 2  → miss → lock taken → waits
request 3  → miss → lock taken → waits
request 1  → saves result in Redis → releases lock
request 2, 3... → read the value from Redis
```

DB receives **1 query instead of 1,000**.

```csharp
var json = await cache.GetStringAsync(key);
if (json != null) return Deserialize(json);

await semaphore.WaitAsync();                       // one at a time
try
{
    json = await cache.GetStringAsync(key);        // check AGAIN: someone may have filled it
    if (json != null) return Deserialize(json);

    var data = await LoadFromDb();
    await cache.SetStringAsync(key, Serialize(data), options);
    return data;
}
finally { semaphore.Release(); }
```

The second check inside the lock is essential. Without it every waiter still queries the DB after getting the lock.

Limitations and trade-offs:
- `SemaphoreSlim` is **per process**: 3 replicas → up to 3 DB queries, not 1 (usually fine). Exactly one needs a **distributed lock** (`SET lock:case:42 NX EX 10`), more complex.
- Waiting requests are slower. If the lock holder crashes or is slow, others wait → use a timeout.
- Lock **per key**, not one lock for everything.
- `HybridCache` (.NET) has built-in stampede protection.

## 3. Fix 2: TTL jitter (cache avalanche)

If 10,000 keys are cached at startup with the same 5-minute TTL, they all expire in the same second → thousands of misses at once (**cache avalanche**).
Fix: add random extra time to each TTL.

```csharp
static TimeSpan TtlWithJitter(TimeSpan baseTtl, double jitterPercent = 0.2)
{
    var extra = baseTtl.TotalSeconds * jitterPercent * Random.Shared.NextDouble();
    return baseTtl + TimeSpan.FromSeconds(extra);
}

await cache.SetStringAsync(key, json, new DistributedCacheEntryOptions
{
    AbsoluteExpirationRelativeToNow = TtlWithJitter(TimeSpan.FromMinutes(5))
});
```

```
Without jitter:  |||||||||||||||||||   all expire at 5:00 → spike
With jitter:     |  | || |  ||  | |    spread out → smooth
```

Protects against **many keys** expiring together. Does **not** protect a single hot key (use Fix 1 / Fix 3).

## 4. Fix 3: Early refresh (stale-while-revalidate)

Refresh the key shortly **before** it expires while still serving the current value. The hot key never goes empty.

```
Hard TTL 5 min, soft expiry 4 min
0:00-4:00   hit → return
4:01        hit (still valid) but old → ONE request refreshes in background, everyone still gets the old value instantly
4:02+       new value in Redis, TTL reset
```

```csharp
public record CacheEntry<T>(T Data, DateTime SoftExpiry);

static readonly ConcurrentDictionary<string, bool> refreshing = new();

public async Task<Case> GetCaseAsync(int id)
{
    var key = $"case:{id}";
    var json = await cache.GetStringAsync(key);

    if (json != null)
    {
        var entry = JsonSerializer.Deserialize<CacheEntry<Case>>(json)!;

        if (DateTime.UtcNow > entry.SoftExpiry && refreshing.TryAdd(key, true))
            _ = Task.Run(() => RefreshAsync(id, key));   // background, only ONE refresher

        return entry.Data;                               // always fast
    }
    return await LoadAndCacheAsync(id, key);             // true miss
}

async Task RefreshAsync(int id, string key)
{
    try { await LoadAndCacheAsync(id, key); }
    finally { refreshing.TryRemove(key, out _); }
}

async Task<Case> LoadAndCacheAsync(int id, string key)
{
    var data = await db.Cases.FindAsync(id);
    var entry = new CacheEntry<Case>(data!, DateTime.UtcNow.AddMinutes(4));   // soft expiry
    await cache.SetStringAsync(key, JsonSerializer.Serialize(entry),
        new DistributedCacheEntryOptions
        { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) });       // hard TTL (safety net)
    return data!;
}
```

Trade-offs:
- Best user experience: no waiting, no spike.
- More code; users see a slightly older value for a short window.
- A background refresh can fail, so keep the hard TTL.

## 5. Summary

| Fix | Protects against |
|---|---|
| **1. Lock (one rebuilder)** | Many requests missing on **one** hot key |
| **2. TTL jitter** | **Many keys** expiring together (avalanche) |
| **3. Early refresh** | A hot key ever becoming empty |

## 6. Interview One-Liners

- Stampede = hot key expires, thousands of requests miss at once and hit the DB with the same query.
- Fixes: single-flight lock (re-check inside the lock), TTL jitter, early refresh (stale-while-revalidate).
- Avalanche = many keys expiring together. Jitter fixes it.
- `HybridCache` in .NET has built-in stampede protection.
