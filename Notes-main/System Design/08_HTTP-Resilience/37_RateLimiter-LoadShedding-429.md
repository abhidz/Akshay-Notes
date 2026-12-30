# 37. HTTP Resilience: Rate Limiter, Load Shedding, 429 and Retry-After

Related notes: [14_RateLimiting.md](../04_APIs-And-Realtime/14_RateLimiting.md) (algorithms), [08_RateLimiting-DependencyScanning-WAF.md](../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md) (security side).

## Problem
Even if every client has timeouts, retries and breakers, the **server still needs to protect itself**. Too many requests can come from a client bug (infinite loop), a sale-day spike, or a retry storm from other services. If the server accepts everything, it gets slower and slower and every request times out.

## Example: why rejecting is better
Server handles 1000 requests/s. Suddenly 1500 requests/s arrive.

| | What happens |
| --- | --- |
| Accept all | Queue grows, everything slow, all 1500 time out, clients retry, load grows more |
| Reject the extra | 1000 served fast and fine, 500 get a quick "busy" answer |

Rejecting is cheap (microseconds). Serving too slowly is expensive. Better to serve most users well than everyone badly.

## Three related tools

### 1. Rate limiting (fairness per client)
"**You** are sending too much." Limit each client (user, API key, IP).
- Response: **429 Too Many Requests** plus `Retry-After`.
- Algorithms: fixed window, sliding window, token bucket (see note 14).

### 2. Load shedding (protect the whole server)
"**I** am overloaded, for everyone." Server drops some requests on purpose, **low priority first**.
- Response: **503 Service Unavailable**, with `Retry-After` if recovery time is known.
- Overload signals: in-flight request count, queue length, CPU, latency.
- Priority example: health checks, login, payment > browse > recommendations > analytics.

### 3. Client-side limiter (protect the dependency from you)
Limit your own outgoing calls so you do not flood Payment. This is the concurrency limiter from the bulkhead topic (#35) or a rate limiter in Polly.

## Rate limiter vs load shedding (both run on the server side)

The difference is **who** is limited and **why**.

| | Rate limiter | Load shedding |
| --- | --- | --- |
| Question | Is THIS client sending too much? | Is the WHOLE server too busy? |
| Looks at | Requests per client (user, API key, IP) | Total load (all clients together) |
| Example | User A sent 150 requests in 10 s, limit 100 | Server at 95% CPU, requests queueing |
| Response | 429 | 503 |

Every client can behave well (100 requests each), and the server can still be overloaded by 10,000 clients at once. Rate limiter does not help there, load shedding does.

## Load shedding explained simply

Restaurant with 10 tables, 50 customers arrive at 8 pm.
- Bad owner: lets everyone in, kitchen overwhelmed, every meal takes 2 hours, everyone leaves angry.
- Good owner: serves 10 tables properly, tells the rest "full, come back in 30 minutes".

Load shedding = the server turns some requests away **on purpose** when too busy, so accepted requests are served well.

Numbers: capacity 1000 req/s, 1500 req/s arrive.

```text
Without shedding:
  1500 enter -> queue grows -> each waits 8 s -> client timeout 5 s -> ALL 1500 fail
  -> clients retry -> more load -> server never recovers

With shedding:
  accept 1000 -> served in 100 ms, success
  reject 500 immediately with 503 + Retry-After -> clients back off
  Result: 1000 users succeed instead of 0
```

How the server knows it is overloaded:

| Signal | Example rule |
| --- | --- |
| In-flight requests | More than 200 running at once, reject new ones |
| Queue length | More than 50 waiting, reject |
| Latency | Average above 2 s, start rejecting |
| CPU / memory | CPU above 90%, reject |

Which to drop first (never random, drop the least important):

| Priority | Examples | When overloaded |
| --- | --- | --- |
| Highest | Health checks, login, payment | Keep always |
| Medium | Browse products, cart | Keep if possible |
| Lowest | Recommendations, analytics, reports | Drop first |

Where implemented: API gateway / load balancer (YARP, NGINX, Envoy, AWS API Gateway) is the best place. Also app middleware with a concurrency limit, or the service mesh.

Client side: receives 503, treats it as transient, waits (backoff + jitter or `Retry-After`), never retries instantly.

One line: **rate limiter controls each client's share, load shedding controls the total.**

## 429 vs 503

| | 429 | 503 |
| --- | --- | --- |
| Meaning | This client sent too much | Server overloaded or unavailable for everyone |
| Who should slow down | That client | Everybody |
| Cause | Per-client limit | Overall capacity |

## C# server side (ASP.NET Core)

```csharp
builder.Services.AddRateLimiter(o =>
{
    // 1) Per-user rate limit -> 429
    o.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon",
        _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 100, TokensPerPeriod = 100,
            ReplenishmentPeriod = TimeSpan.FromSeconds(10), QueueLimit = 0
        }));

    // 2) Global concurrency cap = simple load shedding -> 503
    o.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(_ =>
        RateLimitPartition.GetConcurrencyLimiter("global",
            _ => new ConcurrencyLimiterOptions { PermitLimit = 200, QueueLimit = 0 }));

    o.OnRejected = (ctx, ct) =>
    {
        if (ctx.Lease.TryGetMetadata(MetadataName.RetryAfter, out var ra))
            ctx.HttpContext.Response.Headers.RetryAfter = ((int)ra.TotalSeconds).ToString();
        ctx.HttpContext.Response.StatusCode = 429;   // use 503 for the global cap if you prefer
        return ValueTask.CompletedTask;
    };
});
app.UseRateLimiter();
```

Real load shedding is often smarter (checks priority, so health checks and payments are never dropped). Many teams do it in the **API gateway or service mesh** (YARP, Envoy, NGINX) instead of app code.

## What the caller should do
- Honor `Retry-After` (`ShouldRetryAfterHeader = true`, see note 32).
- Treat 429 and 503 as transient and retryable, but with backoff and jitter, never an instant retry.
- A breaker can count 429 and 503 as failures, so it backs off the whole service.

## Industry
- Stripe, GitHub, X (Twitter): per-key rate limits, 429 and headers like `X-RateLimit-Remaining`.
- Google SRE: load shedding and graceful degradation for cascading-failure control.
- Netflix: adaptive concurrency limits (limit moves up and down with latency).
- Cloud gateways: AWS API Gateway throttling, Azure API Management, Cloudflare.

## Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Strict limits | Strong protection, fair sharing | Rejects legitimate bursts |
| Loose limits | Fewer rejections | Weak protection |
| Queue instead of reject | Absorbs short spikes | Adds latency, can hide overload |
| Per-client limits only | Fair | Does not help if total load is too high |
| Shedding by priority | Critical work survives | Needs priority rules, more complexity |
| Static limit | Simple | Goes stale as capacity changes (adaptive limits solve this) |

## Interview one-liner
> "I limit each client with a rate limiter and return 429 with Retry-After. When the whole service is overloaded I shed load by priority and return 503, because rejecting fast is better than letting every request time out. Clients treat both as retryable with backoff and jitter."

## Quick check
What is the difference between 429 and 503? (429 = this client sent too much. 503 = the server is overloaded for everyone.)

Next: **#10 Combining policies (pipeline order)**.
