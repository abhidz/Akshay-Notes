# Redis Caching (Cache-Aside)

Implemented in this repo: `GET /Case/{id}` cached through Redis.
Previous: [4_Database-Replication.md](../02_Database/4_Database-Replication.md).

---

## 1. Problem

Even with replicas, every read still hits the DB. Most reads ask for the **same data again and again** (`GetCase` on a hot case).

| Problem | Why it hurts |
|---|---|
| Repeated identical reads | Same query runs thousands of times, same answer |
| DB is slow (disk, joins, network) | 10-100 ms per read vs ~1 ms from RAM |
| DB is the scaling bottleneck | More API replicas = more DB load |

---

## 2. Why `IMemoryCache` is not enough

`IMemoryCache` lives inside one process. With 3 API replicas there are 3 separate caches.

```text
Request 1 -> API-1 (cache A: old)   -> stale answer
Request 2 -> API-2 (cache B: new)   -> fresh answer
```

- Each replica warms up separately (more DB hits).
- Invalidating on one replica does not clear the others.
- A restart loses the cache.

**Fix:** one shared cache outside the API processes = Redis.

---

## 3. Redis basics

- Separate server, data in **RAM**, accessed over the network.
- Single-threaded, very fast, shared by all API replicas.
- Stores **bytes** under a key, so objects are serialized (JSON).
- Every key has a **TTL** (auto-expiry).
- When memory is full, an **eviction policy** removes keys (`allkeys-lru` = least recently used).
- **Cache is not the source of truth.** The DB is. Redis can lose data at any time and the app must still work.

---

## 4. Cache-aside pattern

```text
GET /Case/42
   |
   v
Redis GET case:42 ----hit----> return
   | miss
   v
DB query
   |
   v
Redis SET case:42 (JSON, TTL 5 min) -> return
```

- Read: check cache, on miss load from DB and store with TTL.
- **Update/delete: update the DB first, then delete the key.** Do not update the cache itself; the next read repopulates it.
- Order matters: delete-then-update lets a concurrent reader re-cache the old value.
- Not-found results are not cached.

Lists (`GetCases` with filters) are hard to cache: one key per filter combination, and one change invalidates many keys. Options: short TTL, cache only IDs, version key, or do not cache lists.

---

## 5. .NET mapping (this repo)

| Piece | What it does |
|---|---|
| `ICachedQuery` | Marker interface on a query: `CacheKey`, `Expiration` |
| `CachingBehavior<,>` | MediatR pipeline behavior: hit -> return, miss -> `next()` then store |
| `GetCaseByIdQuery` | Implements `ICachedQuery`, key `case:{Id}`, TTL 5 min |
| `IDistributedCache` + `AddStackExchangeRedisCache` | Redis client, `InstanceName = "ec:"` |
| `redis` service in compose | `redis:7-alpine`, `maxmemory 128mb`, `allkeys-lru` |

Fail-safe: any Redis error (down, timeout, bad JSON) is treated as a cache miss and the request falls back to the DB. Short timeouts so a dead Redis does not hang requests.

Verified: first call runs the handler, second call for the same id does not.

---

## 6. L1 + L2 (HybridCache), when needed

```text
Request -> L1 IMemoryCache (per instance, seconds TTL)
        -> L2 Redis (shared)
        -> DB
```

- Takes load off Redis for very hot keys; built-in stampede protection.
- Cost: other instances' L1 is not invalidated, so stale for up to the L1 TTL.
- Not implemented here. Add only if Redis is measurably hot.

---

## 7. Trade-offs

| Gain | Cost |
|---|---|
| Less DB load, faster reads | Stale data up to TTL (eventual consistency) |
| Shared by all replicas | Extra infra, extra network hop, serialization cost |

Do not cache: data that must always be exact (balances, stock at checkout), or data that is already cheap to read.

---

## 8. AWS mapping

| Local | AWS |
|---|---|
| `redis:7-alpine` container | ElastiCache for Redis / Valkey (or Serverless) |
| `ConnectionStrings__Redis` | ElastiCache endpoint (Secrets Manager / config), code unchanged |
| One container | Primary + replicas across AZs with auto failover |
| `maxmemory` + `allkeys-lru` | Node size + parameter group |
| Open port | Private subnet + security group + AUTH + TLS |

AWS runs the servers. Key design, TTLs, invalidation and fallback are still your job.

---

## 9. Crux

- Cache-aside: read cache, on miss read DB and set with TTL.
- Update DB first, then delete the key.
- Redis is shared across replicas; `IMemoryCache` is not.
- The cache is never the source of truth; the app must survive Redis being down.
