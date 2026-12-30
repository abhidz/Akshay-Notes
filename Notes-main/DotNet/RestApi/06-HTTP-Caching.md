# 🧊 HTTP Caching & Application Caching

> **Goal:** improve performance (otherwise caching is useless) — **eliminate requests** where possible and **eliminate full response** transfer. Reduces **network round trips** and **bandwidth**.

## 1️⃣ Cache concepts

- A **cache is a separate component** — a **middleman** of the request–response communication.
- It **receives responses from the API and stores them if they're cacheable**, then serves future requests.
- API has to say **whether to cache** → state is maintained to cache or not.

### Types of HTTP cache
| Type | Where it lives | Shared? |
|------|----------------|:------:|
| **Client / browser cache** | In the client (browser/mobile) | **Private** |
| **Gateway cache** | Server-side (reverse proxy, CDN) | **Shared** |
| **Proxy cache** | On the network (used by large companies, ISPs) | **Shared** |

### Two models
| Model | Mechanism |
|-------|-----------|
| **Expiration** | **Cache-Control: max-age=120** (seconds) — tells how long the response is **fresh**. Also `Expires` header (old; needs synced clocks). |
| **Validation** | Check **freshness** with server using `ETag` / `Last-Modified` → server replies **304 Not Modified** (no body) |

**Headers:** `Cache-Control`, `Expires`, `ETag`, `Last-Modified`, `Age` (seconds the response sat in cache — appears on repeated calls within 120 s).

---

## 2️⃣ `[ResponseCache]` attribute (ASP.NET Core)

```csharp
[HttpGet]
[ResponseCache(Duration = 120)]        // adds header:  Cache-Control: public,max-age=120
public IActionResult Get() => Ok(...);
```
> ⚠️ The attribute **only sets headers** — it **does not cache anything** by itself. You need a **cache store** (browser / proxy) or the **Response Caching Middleware**.

### Cache profiles — reuse the same rule for many endpoints
```csharp
builder.Services.AddControllers(config =>
{
    config.CacheProfiles.Add("240Cache", new CacheProfile { Duration = 240 });
});

[ResponseCache(CacheProfileName = "240Cache")]      // on controller / action
```

### Response Caching Middleware (server-side cache store)
```csharp
builder.Services.AddResponseCaching();
app.UseResponseCaching();         // BEFORE routing/auth middleware… (and UseCors if used)
```
- Acts as a **shared server-side cache**.
- ⚠️ Not a strong cache — **doesn't give validation/expiration control** like a real caching store (use Marvin.Cache.Headers, Varnish, CDN).

---

## 3️⃣ Application-level caching — 2 types in .NET Core

| | **`IMemoryCache`** | **`IDistributedCache`** |
|---|--------------------|--------------------------|
| Where | Inside the **app's memory** | **Shared location** accessible by multiple servers |
| Suits | **Single-server** / sticky sessions | **Web farms / cloud / load balanced** |
| Implementations | built-in | **Redis**, SQL Server, Memcached |

```csharp
builder.Services.AddMemoryCache();

public class MyService(IMemoryCache cache)
{
    public string GetExpensiveData() =>
        cache.GetOrCreate("ExpensiveData", entry =>
        {
            entry.AbsoluteExpiration = DateTimeOffset.Now.AddMinutes(10);
            return ExpensiveDataCalculation();           // only runs on a cache miss
        });
}
```
> See also [Caching (Output / Memory / Distributed)](../DotNet/19-Caching.md).

---

## 4️⃣ Response compression (reduce size)

```csharp
builder.Services.AddResponseCompression();      // ConfigureServices
app.UseResponseCompression();                   // pipeline
```
- Uses **GZIP by default** (best approach to reduce response size, faster transfer).
- Middleware only compresses responses with **Content-Type (MIME types)** in the configured list.

---

## 🧠 Quick recall
- **Expiration** (`max-age`) vs **Validation** (`ETag` → 304).
- `[ResponseCache]` = headers only; the store is separate.
- Memory cache = single node; Distributed (Redis) = many nodes.
- Compress with GZIP.
