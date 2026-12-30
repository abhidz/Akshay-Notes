# 14. Rate Limiting

Status: Implemented and verified — `EC.ApiGateway` enforces a fixed-window, per-client-IP limit (100 req/min) in front of `ec-api` and `sales-api`, using the built-in `Microsoft.AspNetCore.RateLimiting` middleware.

---

## 1. Real Production Problem

Without any limit on how often a client can call an API, one bad actor or one bug degrades the service for everyone:

- **A buggy client retries in a loop** — a frontend bug polls an endpoint every 10ms instead of every 10s, starving CPU/DB connections.
- **A single tenant monopolizes shared infra** — in a multi-tenant system, one customer's bulk job can exhaust the DB connection pool, causing 500s for every other tenant.
- **Credential stuffing / brute force on `/login`** — without limits, thousands of password guesses per minute are possible; rate limiting is often the first, cheapest line of defense.
- **Cascading failure during a partial outage** — if a downstream dependency (DB, RabbitMQ) slows down, unbounded concurrent requests pile up and tip the service into thread-pool starvation — a self-inflicted DDoS.
- **Cost-based abuse** — if an endpoint calls a paid third-party API per request, an uncontrolled request storm becomes a direct dollar cost.

## 2. Why Existing Design Fails

Before this change, `EC.ApiGateway` was a pure pass-through (path-based routing only):

- **Gateway did no gatekeeping** — every request, regardless of volume, was forwarded to the backend cluster.
- **Load balancing is not protection** — 3 `ec-api` replicas just raise the abuse threshold, they don't prevent degradation.
- **No per-client identity on requests** — nothing to key a throttling decision on.
- **Rejecting downstream is wasteful** — a limit enforced only inside `ec-api` means the request already paid for the network hop, a Kestrel thread, and possibly a DB connection before being rejected.
- **No backpressure signal to clients** — no `429`/`Retry-After`, so clients can't self-correct and often retry harder, worsening the problem.

## 3. Architecture

```mermaid
flowchart TD
    Client -->|"request + client IP"| GW[EC.ApiGateway - YARP]

    subgraph GW_Internal["Gateway pipeline"]
        RL[Rate Limiter Middleware]
        Counter[(Per-IP counter,<br/>in-memory fixed window)]
        RL <--> Counter
    end

    GW --> RL
    RL -->|"under limit → forward"| Route{Path match}
    RL -->|"over limit → short-circuit"| Reject["429 Too Many Requests<br/>+ Retry-After header"]

    Route -->|"/case/*"| API1[ec-api replica 1]
    Route -->|"/case/*"| API2[ec-api replica 2]
    Route -->|"/case/*"| API3[ec-api replica 3]
    Route -->|"/sales/*"| SALES[sales-api]
```

- Single enforcement point: all traffic already funnels through `EC.ApiGateway`.
- A rejection costs almost nothing — no Kestrel pipeline in `ec-api`, no DB connection, no thread pool usage downstream.
- In-memory counter is fine for a single gateway instance; a shared store (Redis) would be required for multiple gateway replicas (see Production Challenges).

## 4. Practical Implementation (this repo)

Built-in `Microsoft.AspNetCore.RateLimiting` middleware (ships in ASP.NET Core since .NET 7, no extra NuGet package) — fixed-window algorithm, partitioned by client IP since there's no auth/API key at the gateway yet.

**`appsettings.json`:**
```json
"RateLimiting": {
  "PermitLimit": 100,
  "WindowSeconds": 60
}
```

**`Program.cs`:**
```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.OnRejected = async (context, token) =>
    {
        context.HttpContext.Response.Headers.RetryAfter =
            builder.Configuration["RateLimiting:WindowSeconds"];

        Log.Warning("Rate limit exceeded for {ClientIp} on {Path}",
            context.HttpContext.Connection.RemoteIpAddress,
            context.HttpContext.Request.Path);

        await context.HttpContext.Response.WriteAsync(
            "Rate limit exceeded. Try again later.", token);
    };

    options.AddPolicy("fixed-per-ip", httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: httpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = builder.Configuration.GetValue<int>("RateLimiting:PermitLimit"),
                Window = TimeSpan.FromSeconds(builder.Configuration.GetValue<int>("RateLimiting:WindowSeconds")),
                QueueLimit = 0
            }));
});

app.UseRateLimiter();
app.MapReverseProxy().RequireRateLimiting("fixed-per-ip");
```

Config-driven (`PermitLimit`/`WindowSeconds` tunable per environment without a rebuild), logged via the existing Serilog pipeline so rejections show up alongside normal request logs in Grafana/Loki.

### Try it yourself / code links# 14. Rate Limiting

Status: Implemented and verified — `EC.ApiGateway` enforces a fixed-window, per-client-IP limit (100 req/min) in front of `ec-api` and `sales-api`, using the built-in `Microsoft.AspNetCore.RateLimiting` middleware.

---

## 1. Real Production Problem

Without any limit on how often a client can call an API, one bad actor or one bug degrades the service for everyone:

- **A buggy client retries in a loop** — a frontend bug polls an endpoint every 10ms instead of every 10s, starving CPU/DB connections.
- **A single tenant monopolizes shared infra** — in a multi-tenant system, one customer's bulk job can exhaust the DB connection pool, causing 500s for every other tenant.
- **Credential stuffing / brute force on `/login`** — without limits, thousands of password guesses per minute are possible; rate limiting is often the first, cheapest line of defense.
- **Cascading failure during a partial outage** — if a downstream dependency (DB, RabbitMQ) slows down, unbounded concurrent requests pile up and tip the service into thread-pool starvation — a self-inflicted DDoS.
- **Cost-based abuse** — if an endpoint calls a paid third-party API per request, an uncontrolled request storm becomes a direct dollar cost.

## 2. Why Existing Design Fails

Before this change, `EC.ApiGateway` was a pure pass-through (path-based routing only):

- **Gateway did no gatekeeping** — every request, regardless of volume, was forwarded to the backend cluster.
- **Load balancing is not protection** — 3 `ec-api` replicas just raise the abuse threshold, they don't prevent degradation.
- **No per-client identity on requests** — nothing to key a throttling decision on.
- **Rejecting downstream is wasteful** — a limit enforced only inside `ec-api` means the request already paid for the network hop, a Kestrel thread, and possibly a DB connection before being rejected.
- **No backpressure signal to clients** — no `429`/`Retry-After`, so clients can't self-correct and often retry harder, worsening the problem.

## 3. Architecture

```mermaid
flowchart TD
    Client -->|"request + client IP"| GW[EC.ApiGateway - YARP]

    subgraph GW_Internal["Gateway pipeline"]
        RL[Rate Limiter Middleware]
        Counter[(Per-IP counter,<br/>in-memory fixed window)]
        RL <--> Counter
    end

    GW --> RL
    RL -->|"under limit → forward"| Route{Path match}
    RL -->|"over limit → short-circuit"| Reject["429 Too Many Requests<br/>+ Retry-After header"]

    Route -->|"/case/*"| API1[ec-api replica 1]
    Route -->|"/case/*"| API2[ec-api replica 2]
    Route -->|"/case/*"| API3[ec-api replica 3]
    Route -->|"/sales/*"| SALES[sales-api]
```

- Single enforcement point: all traffic already funnels through `EC.ApiGateway`.
- A rejection costs almost nothing — no Kestrel pipeline in `ec-api`, no DB connection, no thread pool usage downstream.
- In-memory counter is fine for a single gateway instance; a shared store (Redis) would be required for multiple gateway replicas (see Production Challenges).

## 4. Practical Implementation (this repo)

Built-in `Microsoft.AspNetCore.RateLimiting` middleware (ships in ASP.NET Core since .NET 7, no extra NuGet package) — fixed-window algorithm, partitioned by client IP since there's no auth/API key at the gateway yet.

**`appsettings.json`:**
```json
"RateLimiting": {
  "PermitLimit": 100,
  "WindowSeconds": 60
}
```

**`Program.cs`:**
```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.OnRejected = async (context, token) =>
    {
        context.HttpContext.Response.Headers.RetryAfter =
            builder.Configuration["RateLimiting:WindowSeconds"];

        Log.Warning("Rate limit exceeded for {ClientIp} on {Path}",
            context.HttpContext.Connection.RemoteIpAddress,
            context.HttpContext.Request.Path);

        await context.HttpContext.Response.WriteAsync(
            "Rate limit exceeded. Try again later.", token);
    };

    options.AddPolicy("fixed-per-ip", httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: httpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = builder.Configuration.GetValue<int>("RateLimiting:PermitLimit"),
                Window = TimeSpan.FromSeconds(builder.Configuration.GetValue<int>("RateLimiting:WindowSeconds")),
                QueueLimit = 0
            }));
});

app.UseRateLimiter();
app.MapReverseProxy().RequireRateLimiting("fixed-per-ip");
```

Config-driven (`PermitLimit`/`WindowSeconds` tunable per environment without a rebuild), logged via the existing Serilog pipeline so rejections show up alongside normal request logs in Grafana/Loki.

Route/config definitions: [appsettings.json](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/appsettings.json), [Program.cs](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs).

## 5. .NET Code Mapping

| Piece | Role |
|---|---|
| `Microsoft.AspNetCore.RateLimiting` | Built-in middleware, ships in shared framework from .NET 7+ |
| `System.Threading.RateLimiting` | Underlying primitives — `RateLimiter`, `PartitionedRateLimiter<T>`, and the 4 limiter algorithms |
| `AddRateLimiter(options => ...)` | Registers the service + global config (rejection status code, `OnRejected`) |
| `RateLimiterOptions.AddPolicy(name, partitioner)` | Defines a named policy; `partitioner` computes the partition key per request |
| `RateLimitPartition.GetFixedWindowLimiter(...)` | Factory creating a fixed-window limiter scoped to a partition key |
| `PartitionedRateLimiter<HttpContext>` | Runtime object maintaining a `ConcurrentDictionary<string, RateLimiter>` keyed by partition key |
| `app.UseRateLimiter()` | Middleware registration — after forwarded-headers/auth, before endpoint routing |
| `.RequireRateLimiting("policy-name")` | Attaches a named policy to specific routes/endpoints |
| `RateLimiterOptions.OnRejected` | Callback on rejection — sets `Retry-After`, writes the 429 body |

## 6. Production Challenges

- **IP resolution behind Docker/reverse proxies** — if another layer sits in front of the gateway, `RemoteIpAddress` may resolve to the proxy, collapsing all clients into one bucket; needs `UseForwardedHeaders()` with explicitly trusted `KnownProxies`.
- **Multi-instance gateway multiplies the limit** — the in-memory dictionary is per-process; N gateway replicas means an effective limit of `100 × N` unless backed by a shared store (Redis).
- **Fixed-window boundary bursts** — a client can send 100 requests at `:59` and 100 more at `:01`, i.e. 200 in ~2 seconds while technically compliant; sliding window/token bucket avoids this.
- **Memory growth from unique partition keys** — a botnet rotating source IPs creates many dictionary entries; needs eviction/expiry for inactive partitions.
- **Shared-IP users throttled together** — NAT/corporate networks share one public IP, so legitimate users behind it share one budget.
- **Retry storms** — clients that ignore `Retry-After` and retry immediately make overload worse.
- **Observability gap** — without a dashboard/alert on 429 rate, throttling goes unnoticed until a client complains.

## 7. Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Fixed window vs sliding window/token bucket | Simple, cheapest to compute | Allows ~2x burst at window boundaries |
| IP-based key vs API key/user-based | Works with zero auth dependency | Shared-IP users throttled together; weaker identity guarantee |
| In-memory state vs Redis-backed shared counter | No extra infra, no added latency | Breaks down once the gateway has multiple replicas |
| `QueueLimit = 0` vs queuing excess requests | Predictable, bounded resource usage | No smoothing for brief legitimate bursts |
| Global policy vs per-route policies | One config to maintain | Can't give different services different budgets yet |
| Enforced only at the gateway vs also in each service | Cheapest rejection path, single place to maintain | No protection if a client bypasses the gateway (e.g. dev-exposed service ports) |

## 8. Interview Questions

- How does rate limiting differ from throttling and circuit breaking?
- Compare fixed window, sliding window, token bucket, and leaky bucket algorithms — when would you pick each?
- How would you implement rate limiting across multiple instances of the same service (distributed rate limiting)?
- What identifier would you key a rate limit on, and what are the trade-offs of IP vs API key vs user ID?
- What HTTP status code and headers should a rate-limited response return, and why?
- Where should rate limiting be enforced — API gateway, individual service, or both? Justify the trade-off.
- How do you design per-tenant/per-plan rate limits (e.g., free tier vs paid tier)?
- How does a token bucket allow short bursts while still enforcing a steady average rate?
- What problems arise from rate limiting by IP when clients sit behind NAT or a corporate proxy?
- How would you prevent a retry storm after clients start receiving 429s?

## 9. How AWS Provides This

- **Amazon API Gateway** — built-in throttling per API key/usage plan and per stage/method, using a **token bucket** algorithm (`rateLimit` = steady-state requests/sec, `burstLimit` = bucket capacity for short bursts). Usage plans tie an API key to a specific quota and throttle tier, directly mirroring the "API key → clientId → rate limit tier" pattern discussed earlier.
- **AWS WAF** — rate-based rules at the edge (e.g., block/challenge an IP exceeding N requests in a rolling 5-minute window); operates before traffic reaches the application, useful for DDoS/bot mitigation rather than fine-grained API quotas.
- **Amazon CloudFront** — can pair with WAF rate-based rules at the CDN edge, rejecting abusive traffic before it reaches the origin at all.
- **Application Load Balancer** — no native rate limiting by itself; relies on WAF attached to it for this capability.
- **Custom AWS architectures** — commonly implemented with **ElastiCache (Redis)** backing a token-bucket/sliding-window Lua script, used when multiple service instances need a single shared, globally-consistent counter — the AWS-native equivalent of the "Redis-backed shared counter" trade-off noted above.

---

**Related:** [13_ApiGateway.md](13_ApiGateway.md) (the gateway this rate limiter is enforced on).


| Piece | Code |
|---|---|
| Limit config (`PermitLimit`, `WindowSeconds`) | [appsettings.json](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/appsettings.json#L2-L5) |
| `AddRateLimiter` policy registration | [Program.cs](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs#L24-L49) |
| `OnRejected` → 429 + `Retry-After` + Serilog warning | [Program.cs](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs#L30-L39) |
| `UseRateLimiter()` + `RequireRateLimiting("fixed-per-ip")` on the YARP endpoint | [Program.cs](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs#L59-L61) |

## 5. .NET Code Mapping

| Piece | Role |
|---|---|
| `Microsoft.AspNetCore.RateLimiting` | Built-in middleware, ships in shared framework from .NET 7+ |
| `System.Threading.RateLimiting` | Underlying primitives — `RateLimiter`, `PartitionedRateLimiter<T>`, and the 4 limiter algorithms |
| `AddRateLimiter(options => ...)` | Registers the service + global config (rejection status code, `OnRejected`) |
| `RateLimiterOptions.AddPolicy(name, partitioner)` | Defines a named policy; `partitioner` computes the partition key per request |
| `RateLimitPartition.GetFixedWindowLimiter(...)` | Factory creating a fixed-window limiter scoped to a partition key |
| `PartitionedRateLimiter<HttpContext>` | Runtime object maintaining a `ConcurrentDictionary<string, RateLimiter>` keyed by partition key |
| `app.UseRateLimiter()` | Middleware registration — after forwarded-headers/auth, before endpoint routing |
| `.RequireRateLimiting("policy-name")` | Attaches a named policy to specific routes/endpoints |
| `RateLimiterOptions.OnRejected` | Callback on rejection — sets `Retry-After`, writes the 429 body |

## 6. Production Challenges

- **IP resolution behind Docker/reverse proxies** — if another layer sits in front of the gateway, `RemoteIpAddress` may resolve to the proxy, collapsing all clients into one bucket; needs `UseForwardedHeaders()` with explicitly trusted `KnownProxies`.
- **Multi-instance gateway multiplies the limit** — the in-memory dictionary is per-process; N gateway replicas means an effective limit of `100 × N` unless backed by a shared store (Redis).
- **Fixed-window boundary bursts** — a client can send 100 requests at `:59` and 100 more at `:01`, i.e. 200 in ~2 seconds while technically compliant; sliding window/token bucket avoids this.
- **Memory growth from unique partition keys** — a botnet rotating source IPs creates many dictionary entries; needs eviction/expiry for inactive partitions.
- **Shared-IP users throttled together** — NAT/corporate networks share one public IP, so legitimate users behind it share one budget.
- **Retry storms** — clients that ignore `Retry-After` and retry immediately make overload worse.
- **Observability gap** — without a dashboard/alert on 429 rate, throttling goes unnoticed until a client complains.

## 7. Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Fixed window vs sliding window/token bucket | Simple, cheapest to compute | Allows ~2x burst at window boundaries |
| IP-based key vs API key/user-based | Works with zero auth dependency | Shared-IP users throttled together; weaker identity guarantee |
| In-memory state vs Redis-backed shared counter | No extra infra, no added latency | Breaks down once the gateway has multiple replicas |
| `QueueLimit = 0` vs queuing excess requests | Predictable, bounded resource usage | No smoothing for brief legitimate bursts |
| Global policy vs per-route policies | One config to maintain | Can't give different services different budgets yet |
| Enforced only at the gateway vs also in each service | Cheapest rejection path, single place to maintain | No protection if a client bypasses the gateway (e.g. dev-exposed service ports) |

## 8. Interview Questions

- How does rate limiting differ from throttling and circuit breaking?
- Compare fixed window, sliding window, token bucket, and leaky bucket algorithms — when would you pick each?
- How would you implement rate limiting across multiple instances of the same service (distributed rate limiting)?
- What identifier would you key a rate limit on, and what are the trade-offs of IP vs API key vs user ID?
- What HTTP status code and headers should a rate-limited response return, and why?
- Where should rate limiting be enforced — API gateway, individual service, or both? Justify the trade-off.
- How do you design per-tenant/per-plan rate limits (e.g., free tier vs paid tier)?
- How does a token bucket allow short bursts while still enforcing a steady average rate?
- What problems arise from rate limiting by IP when clients sit behind NAT or a corporate proxy?
- How would you prevent a retry storm after clients start receiving 429s?

## 9. How AWS Provides This

- **Amazon API Gateway** — built-in throttling per API key/usage plan and per stage/method, using a **token bucket** algorithm (`rateLimit` = steady-state requests/sec, `burstLimit` = bucket capacity for short bursts). Usage plans tie an API key to a specific quota and throttle tier, directly mirroring the "API key → clientId → rate limit tier" pattern discussed earlier.
- **AWS WAF** — rate-based rules at the edge (e.g., block/challenge an IP exceeding N requests in a rolling 5-minute window); operates before traffic reaches the application, useful for DDoS/bot mitigation rather than fine-grained API quotas.
- **Amazon CloudFront** — can pair with WAF rate-based rules at the CDN edge, rejecting abusive traffic before it reaches the origin at all.
- **Application Load Balancer** — no native rate limiting by itself; relies on WAF attached to it for this capability.
- **Custom AWS architectures** — commonly implemented with **ElastiCache (Redis)** backing a token-bucket/sliding-window Lua script, used when multiple service instances need a single shared, globally-consistent counter — the AWS-native equivalent of the "Redis-backed shared counter" trade-off noted above.

---

**Related:** [13_ApiGateway.md](13_ApiGateway.md) (the gateway this rate limiter is enforced on).
