# 09. API Gateway and Rate Limiting: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 9)
Notes: [13_ApiGateway](../../04_APIs-And-Realtime/13_ApiGateway.md), [14_RateLimiting](../../04_APIs-And-Realtime/14_RateLimiting.md), related: [37_RateLimiter-LoadShedding-429](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [08_RateLimiting-DependencyScanning-WAF](../../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md), [2-Browser-Bff-Api](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

What my POC really has (verified in code): a YARP gateway with path routes `/case` and `/sales`, Serilog request logging, and a built-in ASP.NET Core rate limiter, fixed window, 100 requests per 60 seconds per client IP, in memory, `QueueLimit = 0`, returning 429 with `Retry-After`. It does not have: JWT validation at the gateway (each API validates itself, see the Auth POC), forwarded-headers handling, Redis-backed limits, or a replicated gateway in the code I checked. I say "in my POC" only for what is listed as present.

---

## 1. 🔥 Which concerns belong in the gateway and which must stay in each service?

**Say it:**
"The gateway owns concerns that are the same for every service and cheap to do early: routing, TLS termination, coarse authentication such as validating the token signature, expiry and audience, rate limiting and quotas, request size limits, CORS, request logging with a correlation id, and response compression. The services own everything that needs business knowledge: authorization decisions such as can this user see this case, input validation, business rules, data access, idempotency, and their own resilience toward dependencies. The line I draw is: the gateway can reject a request without knowing what it means, a service cannot. And the gateway must never contain business logic, otherwise it becomes a bottleneck of change and a shared monolith. Also the service must not trust the gateway blindly, it still checks the token."

**Why it's true:**
- Rejecting at the gateway is cheap: no Kestrel thread, DB connection or network hop is spent downstream (from my rate limiting note).
- Fine-grained authz needs resource data, for example case ownership, so it cannot live at the gateway.
- Gateway sprawl is a real failure mode: aggregation, transformation and orchestration logic creeps in and the gateway team becomes a bottleneck for every release.
- In my POC: YARP does routing, rate limiting and logging at the gateway. The Demo.Api does JWT validation and policy-based authorization (scopes, owner handler) itself.

```csharp
// Gateway: cross-cutting only
app.UseSerilogRequestLogging();
app.UseRateLimiter();
app.MapReverseProxy().RequireRateLimiting("fixed-per-ip");

// Service: business authorization stays here
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("CaseOwner", p => p.AddRequirements(new CaseOwnerRequirement()));
```

**More:** [13_ApiGateway.md, sections 1, 2 and 6](../../04_APIs-And-Realtime/13_ApiGateway.md), [Gateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs), [Gateway appsettings.json (routes and clusters)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/appsettings.json), [Demo.Api Program.cs (JWT and policies)](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs), [4_Authorization-401-vs-403.md](../../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md)

**Trap:** *"Can the gateway do the ownership check to save the services work?"* → "No. It would need business data and rules, so every rule change becomes a gateway deploy, and a bypass of the gateway would skip the check."

---

## 2. The gateway is now a bottleneck and a single point of failure. What do you do?

**Say it:**
"I treat it like any critical tier. First, make it stateless and run several instances behind a layer 4 load balancer, in more than one availability zone, with health checks and autoscaling on CPU and request rate. Second, keep it thin: no heavy transformations, no DB calls on the hot path, short timeouts to backends, circuit breakers and outlier ejection so one slow service cannot hold all gateway threads. Third, measure first: is it really the gateway, or a slow backend holding connections? Check connection counts, thread pool, and p99 at the gateway versus the backend. Fourth, reduce what goes through it: service-to-service calls inside the cluster do not need to hop the north-south gateway. If one gateway still carries too many teams, split it by domain, or a BFF per client type. And roll out gateway changes gradually, since a bad config there is a full outage."

**Why it's true:**
- YARP is just ASP.NET Core on Kestrel, so scaling it is scaling a stateless web app. The only state is the rate limit counter, which is why that must move to Redis once there is more than one instance (see Q6).
- A gateway that waits on slow backends holds connections and threads. Timeouts and bulkheads keep it from being the amplifier of a downstream failure.
- Config reload: YARP can reload config without restart, but validate config in CI, canary the change.
- Managed alternatives (AWS API Gateway, Azure API Management, Envoy based) move the availability problem to the vendor but add cost and limits.
- My POC note lists this as a trade-off: single entry point is also a single point of failure, mitigated by running it replicated.

```yaml
# Kubernetes: several gateway replicas, spread across zones, with probes
spec:
  replicas: 3
  template:
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app: gateway } }
      containers:
        - name: gateway
          readinessProbe: { httpGet: { path: /healthz, port: 8080 } }
```

**More:** [13_ApiGateway.md, section 6 (trade-offs)](../../04_APIs-And-Realtime/13_ApiGateway.md), [3_Nginx-LoadBalancer-Proxy.md](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md), [35_Bulkhead-Isolation.md](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md), [docker-compose.yml (gateway and replicas)](../../../../CoreApplication/docker-compose.yml)

**Trap:** *"Put another gateway in front of the gateway?"* → "No. A load balancer in front, yes. Layering gateways adds latency and another failure point without fixing the cause."

---

## 3. Fixed window, sliding window, token bucket, leaky bucket: pick for a public API and justify.

**Say it:**
"For a public API I pick token bucket, per API key. It allows a short burst, which real clients need, while enforcing a steady average rate, and it is cheap: two numbers per key, tokens and last refill time. Fixed window is the simplest but allows double the limit across a boundary. Sliding window fixes that and is smoother, but costs more memory or computation per key. Leaky bucket smooths output into a constant rate, which is right when the backend needs a steady flow, like sending to a downstream with a hard rate cap, but it queues or drops bursts instead of allowing them. So: token bucket for API quotas, sliding window when I need exact counts such as login attempts, leaky bucket or a queue when protecting a fixed-rate downstream, and fixed window when simple and approximate is fine. Amazon API Gateway itself uses token bucket with a rate and a burst."

**Why it's true:**

| | Burst allowed | Memory per key | Accuracy | Good for |
|---|---|---|---|---|
| Fixed window | up to 2x at edge | 1 counter | rough | simple, internal |
| Sliding window log | no | N timestamps | exact | login, strict |
| Sliding window counter | tiny | 2 counters | near exact | general |
| Token bucket | yes, bounded by bucket | 2 numbers | good | public API |
| Leaky bucket | no, smoothed | queue | steady output | fixed-rate downstream |

- Token bucket parameters: `TokenLimit` is the burst, `TokensPerPeriod` over `ReplenishmentPeriod` is the sustained rate.
- Add per-plan tiers: free, standard, enterprise get different buckets.
- Also add a concurrency limit per key, since a few slow expensive calls can hurt more than many cheap ones.

```csharp
options.AddPolicy("per-api-key", ctx =>
    RateLimitPartition.GetTokenBucketLimiter(
        partitionKey: ctx.Request.Headers["X-Api-Key"].ToString(),
        factory: _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 50,                              // burst
            TokensPerPeriod = 10,                         // 10 req/s sustained
            ReplenishmentPeriod = TimeSpan.FromSeconds(1),
            QueueLimit = 0,
            AutoReplenishment = true
        }));
```

**More:** [14_RateLimiting.md, sections 5, 7 and 8](../../04_APIs-And-Realtime/14_RateLimiting.md), [37_RateLimiter-LoadShedding-429.md (token bucket sample)](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [Gateway Program.cs (my fixed-window version)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"Your own POC uses fixed window. Why?"* → "It was the simplest to prove the 429 and `Retry-After` flow end to end. My note records the edge-burst weakness and token bucket or sliding window as the production choice."

---

## 4. Fixed-window rate limiting has a burst problem at the window edge. Show me.

**Say it:**
"Say the limit is 100 per minute with windows aligned to the clock. A client sends 100 requests at 12:00:59, which is the end of window one, all allowed. One second later at 12:01:00 a new window starts and the counter resets, so they send another 100, all allowed. That is 200 requests in about 2 seconds, while each window on its own stayed within the limit. So the real worst case is double the intended rate for a short time. A sliding window avoids it because it counts the last 60 seconds from now, not from the clock minute. A token bucket avoids it because the bucket is already empty after the first 100, and refills only at the steady rate."

**Why it's true:**
```text
Limit 100 per minute, fixed windows:

 window 1 (12:00:00 - 12:00:59)        window 2 (12:01:00 - 12:01:59)
 ......................[100 reqs]|[100 reqs]......................
                    12:00:59      12:01:00
                    -> 200 requests in 2 seconds, both windows "within limit"
```
- With a sliding window counter, the estimate is `current_count + previous_count x (portion of previous window still in range)`. At 12:01:01 the previous window still counts for about 59/60, so the second burst is mostly rejected.
- This is an approximation, small error, accepted for the saving in memory.
- Whether the doubling matters depends on what you protect. For a DB that can take 200 in 2 seconds it is fine. For a login endpoint it is not.

```csharp
// Sliding window in the built-in limiter: 100 per minute, tracked in 6 segments of 10 s
RateLimitPartition.GetSlidingWindowLimiter(key, _ => new SlidingWindowRateLimiterOptions
{
    PermitLimit = 100,
    Window = TimeSpan.FromMinutes(1),
    SegmentsPerWindow = 6,
    QueueLimit = 0
});
```

**More:** [14_RateLimiting.md, section 6 (fixed-window boundary bursts)](../../04_APIs-And-Realtime/14_RateLimiting.md), [Gateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"Does the sliding window fully remove the burst?"* → "With segments it is close, not exact. The exact version is a sliding log, one timestamp per request, which costs memory."

---

## 5. Per-IP rate limiting breaks for users behind a corporate NAT. What do you use instead?

**Say it:**
"Behind a corporate NAT or mobile carrier, thousands of users share one public IP, so a per-IP limit throttles innocent people together, and the reverse also happens: an attacker rotating through many IPs escapes it. So I key on identity wherever I have it. For authenticated calls I key on user id or the `sub` claim, or tenant id for tenant quotas. For machine clients I key on API key or client id. IP is only the fallback for anonymous endpoints like login or signup, and there I use a higher limit and combine IP with other signals such as the username being attempted, or a device or cookie id. One thing to get right: behind a proxy or load balancer, the remote address is the proxy, so I must read the client address from `X-Forwarded-For` through the forwarded headers middleware with trusted proxies configured. Otherwise everyone shares the proxy's IP and the limit becomes global, or an attacker can spoof the header."

**Why it's true:**
- Layer the limits: a per-user limit, a per-tenant limit, and a loose per-IP limit as a backstop against floods.
- Rate limiting must run after authentication to see the user. Order: forwarded headers, authentication, then rate limiter.
- Login endpoints: limit per account and per IP separately, so one attacker cannot lock out a victim by guessing, which is why lockout is also considered with care.
- In my POC the limit is per IP, and the note itself lists the gaps: NAT users share a budget, and without `UseForwardedHeaders` plus known proxies a proxy would collapse all users into one bucket. I did not find forwarded headers set up in the repo code, so that is a known gap.

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // only trust your own LB
});
app.UseForwardedHeaders();
app.UseAuthentication();
app.UseRateLimiter();

options.AddPolicy("per-user", ctx =>
{
    var key = ctx.User.FindFirst("sub")?.Value ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon";
    return RateLimitPartition.GetTokenBucketLimiter(key, _ => new TokenBucketRateLimiterOptions
        { TokenLimit = 100, TokensPerPeriod = 100, ReplenishmentPeriod = TimeSpan.FromSeconds(10), QueueLimit = 0 });
});
```

**More:** [14_RateLimiting.md, sections 6 and 7](../../04_APIs-And-Realtime/14_RateLimiting.md), [Security: Rate limiting](../../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md), [Gateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"Memory grows with unique keys. A botnet sends one request from a million IPs."* → "Idle partitions must be evicted, and per-IP limiting does not help there. That is what the CDN or WAF layer, with rate-based and reputation rules, is for."

---

## 6. Your rate limiter keeps counters in memory per instance. With 5 instances, what is the real limit and how do you fix it?

**Say it:**
"The counter lives in each process, so each instance enforces its own limit. If the limit is 100 per minute and the load balancer spreads a client's requests across 5 instances, the client can get up to 500 per minute. The real limit is somewhere between 100 and 500, depending on how requests are spread, which also makes it unpredictable. There are three fixes. First, a shared store: keep the counter in Redis with an atomic operation, a Lua script, so all instances see one count. That is the standard answer, at the cost of a Redis call per request and a new dependency. Second, route by key: make the load balancer send the same client to the same instance with consistent hashing, so local counters are accurate, but it breaks when instances scale or fail. Third, approximate: give each instance limit divided by N, which is cheap but wrong when load is uneven. And I decide what happens when Redis is down: fail open, allow traffic, for availability on normal APIs, or fail closed for sensitive ones like login."

**Why it's true:**
- My own note says it: a multi-instance gateway multiplies the effective limit by N unless backed by a shared store. My POC counters are in memory, so that is a known limit of the demo.
- Redis cost: roughly one round trip per request, usually sub-millisecond to a few ms in the same zone. Mitigate with local pre-check, batching of permits, or a local token cache refilled from Redis.
- Atomicity matters: a read then write from two instances races. A Lua script or `INCR` with `EXPIRE` in one step does not.
- Keep the Redis key bounded with TTL so unique keys do not grow forever.

```csharp
// Fixed-window counter in Redis, atomic via Lua (INCR + EXPIRE in one step)
private const string Script = @"
local c = redis.call('INCR', KEYS[1])
if c == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return c";

public async Task<bool> AllowAsync(string clientId, int limit, int windowSeconds)
{
    var window = DateTimeOffset.UtcNow.ToUnixTimeSeconds() / windowSeconds;
    var key = $"rl:{clientId}:{window}";
    var count = (long)await _db.ScriptEvaluateAsync(Script, new RedisKey[] { key }, new RedisValue[] { windowSeconds });
    return count <= limit;
}
// Wrap in try/catch: on RedisException decide fail-open (return true) or fail-closed
```

**More:** [14_RateLimiting.md, sections 3, 6 and 7](../../04_APIs-And-Realtime/14_RateLimiting.md), [8_Redis-Basics-And-Cache-Aside.md](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md), [10_Redis-Eviction-HotKey-BigKey.md (hot key risk)](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md), [Gateway Program.cs (in-memory version)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"Redis is a single point of failure for every request now."* → "Which is why I fail open for normal traffic, set a tight timeout on the Redis call, and keep a local fallback limiter at a generous per-instance value."

---

## 7. What do you return when a request is limited, and what should well-behaved clients do?

**Say it:**
"I return `429 Too Many Requests` with a `Retry-After` header, in seconds or an HTTP date, and a small body in the standard problem details format saying what was exceeded. I add rate limit headers so clients can self-regulate: the limit, how many are remaining, and when it resets. The common names are `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and there is also an IETF draft for `RateLimit` headers (verify the current status before citing). 429 is for a single client over their limit. If the whole service is overloaded I use 503 with `Retry-After`. A well-behaved client honours `Retry-After`, and if it is absent uses exponential backoff with jitter, retries only safe or idempotent calls, caps its retries, and limits its own outgoing rate with a client-side limiter so it never gets there. Clients that retry instantly cause a retry storm, which makes the overload worse."

**Why it's true:**
- 429 is retryable by definition. 403 is wrong, since the user may do the same call later. 400 is wrong too.
- Jitter spreads retries so thousands of clients do not come back at the same second.
- Also count 429s as a metric and alert on a sudden rise, per client. That could be abuse, or a client bug.
- A circuit breaker on the caller side can count 429 and 503 as failures so it backs off the whole service.
- My POC does 429 plus `Retry-After` (set to the window length in seconds) and logs a warning with client IP and path. It returns a plain text body, not problem details, and has no `X-RateLimit-*` headers yet.

```csharp
options.OnRejected = async (ctx, ct) =>
{
    var http = ctx.HttpContext;
    if (ctx.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retry))
        http.Response.Headers.RetryAfter = ((int)Math.Ceiling(retry.TotalSeconds)).ToString();

    http.Response.StatusCode = StatusCodes.Status429TooManyRequests;
    await http.Response.WriteAsJsonAsync(new ProblemDetails
    {
        Status = 429, Title = "Too many requests",
        Detail = "Rate limit exceeded. Retry after the time in the Retry-After header."
    }, ct);
};
```

**More:** [14_RateLimiting.md, sections 4 and 6](../../04_APIs-And-Realtime/14_RateLimiting.md), [37_RateLimiter-LoadShedding-429.md, "What the caller should do"](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [32_Backoff-And-Jitter.md](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md), [Gateway Program.cs (OnRejected)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"429 or 503 for rate limiting?"* → "429 when this client is over its limit. 503 when the server is overloaded for everyone. Different cause, different client reaction."

---

## 8. 🧠 Gateway vs BFF vs service mesh: where does each fit?

**Say it:**
"They solve different problems in different places. The API gateway is the north-south edge, between the outside world and my services: one entry point, routing, TLS, coarse auth, rate limits, for all clients. A BFF, backend for frontend, is a thin server made for one specific client, such as the web SPA or the mobile app. It shapes and aggregates the data that client needs, and for a browser it can hold the session, keeping tokens out of JavaScript. A service mesh, like Istio or Linkerd, is east-west, between services inside the cluster: mutual TLS, retries, timeouts, circuit breaking and telemetry done by sidecars or node proxies without changing app code. In one system I can have all three: gateway at the edge, a BFF per client behind it or as the edge for the browser, and a mesh for service to service traffic. In my Auth POC the BFF is a YARP app that holds the session cookie and swaps it for a bearer token toward the API."

**Why it's true:**

| | Gateway | BFF | Service mesh |
|---|---|---|---|
| Direction | north-south, all clients | north-south, one client type | east-west |
| Owner | platform team | frontend team | platform team |
| Typical jobs | routing, TLS, rate limit, coarse auth | aggregation, session, shaping data | mTLS, retries, timeouts, telemetry |
| Contains business logic | no | UI-oriented only | no |

- Do not add a mesh early. It adds operational cost, sidecar latency and memory. Adopt when you have many services and need uniform mTLS and policy.
- Overlap risk: retries in the app, in the mesh and in the gateway multiply. Pick one layer for retries.
- A BFF removes the need for tokens in the browser: it keeps access and refresh tokens server-side and the browser holds only an HttpOnly cookie, plus CSRF protection.
- My repo has a gateway (YARP with rate limiting) and a separate BFF POC (YARP with cookie to bearer transform, CSRF header check). There is no mesh in my repo, so that part is conceptual.

```csharp
// BFF (from my Auth POC): swap the session cookie for the access token toward the API
builderContext.AddRequestTransform(async ctx =>
{
    var accessToken = await ctx.HttpContext.GetTokenAsync("access_token");
    ctx.ProxyRequest.Headers.Remove("Cookie");
    if (accessToken is not null)
        ctx.ProxyRequest.Headers.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
});
```

**More:** [1_Concept-And-Flow.md (BFF)](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md), [2_Boilerplate-3-Apps-YARP.md](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/2_Boilerplate-3-Apps-YARP.md), [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs), [Gateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs), [13_ApiGateway.md](../../04_APIs-And-Realtime/13_ApiGateway.md)

**Trap:** *"Isn't a BFF just another gateway?"* → "It looks similar, but a gateway is generic and shared by all clients, a BFF is owned by one frontend team and tailored to its needs. If one BFF serves every client it has become a gateway."

---

## 9. How does the gateway authenticate, and does the downstream service still validate the token?

**Say it:**
"The client sends a bearer JWT issued by the identity provider. The gateway validates it: signature using the provider's public keys from the JWKS endpoint, expiry, issuer and audience. If it is invalid, it returns 401 and the request never reaches a service. Valid requests are forwarded with the token, or with identity headers. And yes, the downstream service still validates the token, or at least verifies something cryptographic. The reasons: defence in depth, because the gateway can be bypassed by a misconfigured network, an internal caller, or a compromised pod. Services also need the claims for authorization anyway, such as scopes and the user id for ownership checks. Zero trust means the network position does not prove identity. If I want to avoid double validation cost, I can use the mesh with mutual TLS plus a signed internal token, but I do not trust unauthenticated identity headers like `X-User-Id`, because anyone who reaches the service can forge them."

**Why it's true:**
- JWT validation is local: no call to the identity provider per request, only a cached key set. Cost is a signature check, microseconds.
- 401 means not authenticated, 403 means authenticated but not allowed. The gateway can do 401 and coarse scope checks, services do 403 on resource rules.
- Token audience: the gateway token may need a different `aud` per downstream, or use token exchange for service-to-service calls, so a stolen token for one API cannot be replayed on another.
- In my repo: the gateway has no authentication yet. Each API validates the JWT itself with `AddJwtBearer` against the Keycloak authority and audience, and applies scope and owner policies. The BFF turns the session cookie into a bearer token. Honest limit: that is the "downstream validates" half, I did not build gateway-level validation.

```csharp
// Same JwtBearer config can sit on the gateway and on each service
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = builder.Configuration["Auth:Authority"];   // JWKS discovered from here
        o.Audience = builder.Configuration["Auth:Audience"];
        o.RequireHttpsMetadata = true;                           // false only in a sandbox
    });

// Gateway: require an authenticated user on proxied routes, per route policy
app.MapReverseProxy().RequireAuthorization();
```

**More:** [2_Demo-Api-JWT-Validation.md](../../05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md), [4_Authorization-401-vs-403.md](../../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md), [2_OAuth2-vs-OIDC-vs-JWT.md](../../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md), [Demo.Api Program.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs), [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs), [Gateway Program.cs (no auth yet)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"The gateway already checked it. Re-checking is wasted CPU."* → "It is microseconds, and it removes the assumption that nothing can reach the service except the gateway. That assumption fails in real incidents."

---

### Quick recall
Gateway: routing, TLS, coarse auth, rate limit, logging. Services: business authz, validation, rules. Scale the gateway as a stateless tier, multi-zone, thin, with timeouts. Token bucket for public APIs, sliding window for exact, leaky for steady output, fixed window is simple but bursts 2x at the edge (100 at :59, 100 at :01). Key on user or API key, IP only as fallback, and configure forwarded headers with trusted proxies. In-memory per instance means up to N times the limit: use Redis with an atomic Lua script, and choose fail-open or fail-closed. Return 429 plus `Retry-After`, clients back off with jitter. Gateway is north-south for all, BFF is per-client, mesh is east-west. Gateway validates the JWT, the service validates again.

Next: Topic 10, Partitioning, Sharding, Consistent Hashing.
