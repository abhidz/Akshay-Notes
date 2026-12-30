# Redis: Eviction, Hot Key, Big Keys

Concept note (theory + interview prep). Follows [9_Redis-Cache-Stampede.md](9_Redis-Cache-Stampede.md).

---

## 1. Eviction

### Problem
Redis keeps everything in RAM and RAM is limited (`maxmemory 128mb` in this repo's compose). When full, Redis must either **evict** keys or **reject writes** (`OOM command not allowed`). For a cache, rejecting writes means the app starts failing, so we usually let Redis evict the least useful keys.

### From your code
Eviction is invisible. An evicted key is just a **cache miss** (slower response, not an error):

```csharp
var json = await cache.GetStringAsync("case:42");
if (json == null)                       // never cached, expired, OR evicted: same thing
    json = await LoadFromDbAndCache(42);
```

The app must survive any key vanishing at any time.

### Who defines it, and where
A **Redis server setting**, not C# code. Set by you (dev / DevOps):

| Where | How |
|---|---|
| Docker Compose (this repo) | `command: redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru` |
| `redis.conf` | `maxmemory 128mb` / `maxmemory-policy allkeys-lru` |
| Runtime | `CONFIG SET maxmemory-policy allkeys-lru` |
| AWS ElastiCache | Parameter group (`maxmemory-policy`); node size decides memory |

- `maxmemory`: the limit. When reached, the policy kicks in.
- `maxmemory-policy`: what to do when full.

### Policies (8 names, 3 behaviors)

| Behavior | Policies |
|---|---|
| Reject new writes | `noeviction` |
| Evict from **all keys** | `allkeys-lru`, `allkeys-lfu`, `allkeys-random` |
| Evict only keys **with a TTL** | `volatile-lru`, `volatile-lfu`, `volatile-random`, `volatile-ttl` |

- **LRU:** evict the least recently used. **LFU:** evict the least frequently used.
- `volatile-ttl`: evict the key with the shortest remaining TTL.

Gotcha: "volatile" = key has a TTL. A key written **without** expiration can never be evicted by a `volatile-*` policy. If all keys lack a TTL, Redis behaves like `noeviction`.

```csharp
// has TTL → volatile policies can evict it
await cache.SetStringAsync(key, json, new DistributedCacheEntryOptions
    { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) });

// NO TTL → volatile policies never evict it, memory can fill with these
await cache.SetStringAsync(key, json);
```

### Which to choose
- **Pure cache → `allkeys-lru`** (this repo).
- Redis holds data you can't lose → `noeviction`.

### Trade-offs
- Eviction keeps Redis alive (no errors when full).
- Redis may evict a key you still needed → extra DB hit.
- Constant eviction = cache too small. Check the hit rate.

---

## 2. Hot Key

### Problem
One key gets a huge share of traffic (flash sale `product:iphone`, 100,000 req/s on the same key).

### How keys map to nodes
There is **no load balancer**. The key's hash decides the node (Redis Cluster):

```
key → CRC16(key) % 16384 → hash slot → the node that owns that slot
```

- 16,384 slots are split among nodes (e.g. Node 1: 0-5460, Node 2: 5461-10922, Node 3: 10923-16383).
- The **client library** (StackExchange.Redis) learns the slot map and sends each command to the right node:

```csharp
var mux = await ConnectionMultiplexer.ConnectAsync("node1:6379,node2:6379,node3:6379");
var db = mux.GetDatabase();
await db.StringGetAsync("case:42");   // library hashes the key → right node
```

### Why a hot key hurts and more nodes don't fix it
The same key always hashes to the same slot → the same node. Redis is single-threaded, so that node maxes out CPU/network while other nodes sit idle, and **other keys on that node suffer too**. More nodes spread *many different keys*, not *one key*.

Stampede vs hot key: stampede = key **missing**, DB flooded. Hot key = key **present**, Redis flooded.

### Fixes (one-liners)
- **Local in-memory cache (L1) in front of Redis**: most hot reads never reach Redis. In .NET: `HybridCache`.
  ```csharp
  var data = await hybridCache.GetOrCreateAsync("product:iphone",
      async ct => await LoadFromDb(ct),
      new HybridCacheEntryOptions { LocalCacheExpiration = TimeSpan.FromSeconds(5) });
  ```
- **Replicate the hot key**: `product:iphone:1`, `:2`, `:3`, read a random one so copies land on different nodes.
- **Read from replicas** of the owning node.

Trade-off of L1: other instances' L1 isn't invalidated, so stale up to the L1 TTL.

---

## 3. Big Keys

### Problem
A single key with a huge value (50 MB JSON, a list with millions of items):

```csharp
await cache.SetStringAsync("all-cases", JsonSerializer.Serialize(allCases)); // 100,000 cases in ONE key
```

Redis runs commands **one at a time on a single thread**, so while it handles the big key, **everything else waits**:

```
GET all-cases (50 MB) → 200 ms to read and send
   requests for tiny keys wait behind it → latency spike for everyone
```

Also: heavy network bandwidth and API-side deserialization, uneven memory on one node, `DEL` of a huge key can freeze Redis, slow eviction/replication.

### Fixes
1. **Split into small keys (one per item):**
   ```csharp
   foreach (var c in cases)
       await cache.SetStringAsync($"case:{c.Id}", Serialize(c), options);
   ```
2. **Cache IDs or one page**, not the whole list:
   ```csharp
   await cache.SetStringAsync($"cases:page:{pageNo}", Serialize(pageOf20), options);
   ```
3. **Redis hash** for related fields, fetch only what you need:
   ```csharp
   await db.HashSetAsync("case:42", new HashEntry[] { new("status", "Open"), new("assignedTo", "Ravi") });
   var status = await db.HashGetAsync("case:42", "status");   // only one field
   ```
4. **Compress** (GZip/Brotli) values you must keep large.
5. **Delete with `UNLINK`** (frees memory in the background) instead of `DEL`:
   ```csharp
   await db.ExecuteAsync("UNLINK", key);
   ```

Rule of thumb: keep values **small (KBs, not MBs)**. Many small keys beat one huge key.

---

## 4. Interview One-Liners

- Eviction is a server setting (`maxmemory-policy`). Use `allkeys-lru` for a pure cache. An evicted key is just a cache miss.
- Hot key: one key on one node overloads it, and more nodes don't help. Fix with an L1 local cache (`HybridCache`) or key replication.
- Big key: blocks single-threaded Redis. Split into small keys, cache pages/IDs, use `UNLINK`.
- Key → node: `CRC16(key) % 16384` slot, routed by the client library, not a load balancer.
