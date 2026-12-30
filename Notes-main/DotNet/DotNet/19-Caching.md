# 🗃️ Caching (Output / Response / Memory / Distributed)

> **Rule of thumb:** Frequently used, rarely changing data → **cache it**.

## ❓ Interview Q&A

### 1. What is Output Caching?
Caching the **entire response** of a request (HTML, JSON…) so repeated requests skip the work.
Can be at **client** or **server** level.

### 2. `IMemoryCache` vs `IDistributedCache`

| | `IMemoryCache` | `IDistributedCache` |
|---|----------------|---------------------|
| Stored | In the **server's memory** | External store (Redis, SQL Server) |
| Speed | ⚡ Fastest | Slightly slower (network) |
| Shared across instances | ❌ No | ✅ **Yes** |
| Use | Single server | Cloud / microservices / multiple instances |

> Both are **programmatic** caches for **data objects**, not whole HTTP responses.

### 3. HybridCache / FusionCache?
Combines **L1 (in-memory)** + **L2 (distributed)** with stampede protection (only one caller regenerates a missing value), so you get speed **and** sharing.

### 4. Caching patterns
- **Cache-aside** (lazy loading) — most common ⭐
- Read-through / Write-through / Write-behind
- Time-based expiry (TTL), sliding expiration

---

## 1️⃣ Response caching (HTTP headers)

```csharp
builder.Services.AddResponseCaching();
app.UseResponseCaching();

[ResponseCache(Duration = 60, Location = ResponseCacheLocation.Client, NoStore = false)]
public IActionResult Get() => Ok(...);
```

| Option | Meaning |
|--------|---------|
| `Duration` | Seconds to cache |
| `Location` | `Any` (client + server) · `Client` (browser only) · `None` (no caching) |
| `NoStore` | `true` → never cache |

## 2️⃣ Manual caching with `IMemoryCache` (cache-aside)

```csharp
if (!_memoryCache.TryGetValue("cachedData", out string cachedData))
{
    // Cache miss → create data
    cachedData = "This is the cached data.";
    _memoryCache.Set("cachedData", cachedData, TimeSpan.FromMinutes(5));   // cache for 5 min
}
return Ok(cachedData);
```
For more control (custom output caching) use `IMemoryCache` or `IDistributedCache`.

---

## 🚦 Related: Rate Limiting
*"What is rate limiting and which types do you know?"* — Limits how many requests a client can make in a time window (protects against abuse/DoS).
Built-in (.NET 7+): **Fixed window · Sliding window · Token bucket · Concurrency**.

```csharp
builder.Services.AddRateLimiter(o =>
    o.AddFixedWindowLimiter("fixed", opt => { opt.PermitLimit = 100; opt.Window = TimeSpan.FromMinutes(1); }));
app.UseRateLimiter();
```
