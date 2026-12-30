# Redis: Why Cache, Basics, Cache-Aside

Concept note (theory + interview prep). Follows [7_Pagination-Offset-vs-Keyset.md](../02_Database/7_Pagination-Offset-vs-Keyset.md).
Implementation in this repo: [../5_Redis-Caching.md](5_Redis-Caching.md).

---

## 1. Why a cache?

`GET /Case/42` is called thousands of times a minute and the answer is the **same**.

```
Request → API → SQL Server (disk, joins) → answer    (~20-100 ms)
Request → API → SQL Server → same answer
```

Every request repeats the same work, so the DB becomes the bottleneck. More API servers only send more load to it.
**Cache** = keep the answer in **RAM** (~1 ms, about 100x faster than a DB query that reads disk and joins).

### Why not `IMemoryCache`?
It lives **inside one API process**. 3 replicas = 3 separate caches.

```
Request 1 → API-1 (cache A: old value) → stale
Request 2 → API-2 (cache B: new value) → fresh
```

Problems:
- **Stale / inconsistent:** invalidating on one replica doesn't clear the others.
- **Cold start per replica:** each replica fills its cache separately, so a hot key is loaded from the DB once per replica. After a deploy or restart all caches are empty → every request is a **miss** → sudden DB spike.
- A restart loses the cache.

**Redis** = a separate server, data in RAM, shared by all replicas. The first request fills it and every replica benefits. It survives API restarts.

```
API-1 ┐
API-2 ├──→ Redis (one shared cache) ──miss──→ SQL Server
API-3 ┘
```

## 2. Redis basics

- Stores **key → value** in RAM, e.g. `case:42 → {"id":42,"status":"Open"}`.
- The value is **bytes**. The app serializes (JSON) before saving and deserializes after reading.
- Has richer types (list, set, hash, sorted set), but caching mostly uses string + JSON.
- Fast because: data is in RAM, key lookup is O(1), commands run **single-threaded** (no locking overhead).
  Consequence: one slow command blocks everyone (big keys topic, later).
- Memory is limited (`maxmemory 128mb` in this repo's compose). When full, Redis **evicts** keys (eviction topic, later).

### TTL (time to live)

```
SET case:42 "{...}" EX 300      → auto-deleted after 300 s
```

TTL does two jobs:
1. **Limits memory:** keys never read again are cleaned automatically.
2. **Caps staleness** when invalidation fails.

If you delete the key on every update, data is fresh whatever the TTL. TTL is the **safety net** for when the delete doesn't happen or doesn't work:

| Situation | What goes wrong |
|---|---|
| `DEL` call fails (Redis timeout/down) | Old value stays in cache |
| Someone edits the DB directly (script, admin, another service) | Your app never deletes the key |
| Race: a reader re-caches an old value just before your delete | Stale value stays |
| Hard-to-invalidate data (lists, filters) | You can't know which keys to delete |

With a TTL the worst case is "stale for at most 5 min", not "stale forever".

> **The cache is not the source of truth. The DB is.** Redis can lose data any time (restart, eviction, crash). The app must still work with just the DB.

## 3. Cache-aside pattern

The app manages the cache itself. Redis never talks to the DB.

### Read

```
GET /Case/42
   ↓
Redis GET case:42
   ├─ hit  → return
   └─ miss → query DB → Redis SET case:42 (TTL 5 min) → return
```

```csharp
var json = await cache.GetStringAsync("case:42");
if (json != null) return JsonSerializer.Deserialize<Case>(json);   // hit

var c = await db.Cases.FindAsync(42);                              // miss → DB
if (c != null)
    await cache.SetStringAsync("case:42", JsonSerializer.Serialize(c),
        new DistributedCacheEntryOptions
        { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) });
return c;
```

### Write

```csharp
await db.SaveChangesAsync();           // 1. DB first (committed)
await cache.RemoveAsync("case:42");    // 2. then delete the CACHE key (not the DB row)
```

`DELETE case:42` means delete the key from **Redis**, not the case from the DB. The next read reloads it.

### Why delete instead of updating the cache?
Simpler and safer: the next read rebuilds from the DB (source of truth). Writing the new value yourself risks two writers racing and leaving an older value in Redis.

### Why DB first, then delete? (A = request updating, B = request reading)

**Wrong order: clear cache, then update DB** (case `Open` → `Closed`)

| Time | Who | Action | DB | Redis |
|---|---|---|---|---|
| 1 | A | `DELETE case:42` | Open | *(empty)* |
| 2 | B | Cache miss → reads DB, gets **Open** | Open | *(empty)* |
| 3 | B | Saves Open into Redis | Open | **Open** |
| 4 | A | Updates DB to Closed | **Closed** | Open |

DB = Closed, cache = Open, and nobody clears it again → stale until TTL.

**Right order: update DB, then delete**

| Time | Who | Action | DB | Redis |
|---|---|---|---|---|
| 1 | A | Updates DB to Closed | Closed | Open |
| 2 | A | `DELETE case:42` | Closed | *(empty)* |
| 3 | B | Miss → loads **Closed** → caches it | Closed | **Closed** |

The cache is refilled by whoever reads next. You want that refill to happen **after** the DB has the new value.

Also: delete **after the DB transaction commits** (after `SaveChangesAsync()` returns). If you delete before commit, B can read the old committed value and re-cache it.
A small race still exists with the right order → that's why the TTL safety net matters.

### Practical rules
- Don't cache "not found" (or use a short TTL; see penetration later).
- Redis down = cache miss → fall back to the DB.

### Trade-offs
- Simple; only data that is actually read gets cached.
- First read after expiry/delete is slow (miss).
- Data can be briefly stale if the delete fails or a race happens.

## 4. Interview One-Liners

- Cache-aside: read cache, on miss read DB and set with TTL. On write, update DB then delete the key.
- `IMemoryCache` is per instance (stale, cold start per replica). Redis is shared.
- TTL limits memory and caps staleness when invalidation fails.
- Delete the key after the DB commit, or a reader can re-cache the old value.
- The cache is never the source of truth. The app must survive Redis being down.
