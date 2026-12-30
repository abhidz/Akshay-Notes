# 21. HTTP Resilience: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 21)
Notes: [29_HTTP-Resilience-Intro](../../08_HTTP-Resilience/29_HTTP-Resilience-Intro.md), [30_Timeouts](../../08_HTTP-Resilience/30_Timeouts.md), [31_Retry](../../08_HTTP-Resilience/31_Retry.md), [32_Backoff-And-Jitter](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md), [33_Idempotency-And-Safe-Retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md), [34_Circuit-Breaker](../../08_HTTP-Resilience/34_Circuit-Breaker.md), [35_Bulkhead-Isolation](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md), [36_Fallback](../../08_HTTP-Resilience/36_Fallback.md), [37_RateLimiter-LoadShedding-429](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [38_Combining-Policies-Pipeline-Order](../../08_HTTP-Resilience/38_Combining-Policies-Pipeline-Order.md), [39_DotNet-Implementation-POC](../../08_HTTP-Resilience/39_DotNet-Implementation-POC.md), [40_Observability-Of-Resilience](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md), [41_Testing-Resilience](../../08_HTTP-Resilience/41_Testing-Resilience.md), [42_Interview-Angle](../../08_HTTP-Resilience/42_Interview-Angle.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and code to open for detail.

This topic is backed by a real, runnable POC: `ResiliencePoc` (Order API calling a fake Payment API with a chaos switch). Where I say "in my POC", it is verified in these files:
- [Order API Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs): the pipelines (bulkhead, retry, breaker, timeout; fallback for recommendations)
- [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs): maps each failure to one clear exception
- [ChaosActionFilter.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosActionFilter.cs) and [ChaosMode.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosMode.cs): slow, drop, flaky, 503, 429
- [PaymentsController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Controllers/PaymentsController.cs) and [InMemoryPaymentStore.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Payments/InMemoryPaymentStore.cs): where the duplicate charges show up

The POC numbers I quote come from my notes ([42_Interview-Angle](../../08_HTTP-Resilience/42_Interview-Angle.md), section 5, and [40_Observability-Of-Resilience](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md)). Idempotency is described in notes but is not coded in the POC.

---

## 1. 🔥 A downstream service gets slow (not down). Describe the cascade that can take your whole system down and every defense you would put in place.

**Say it:**
"Slow is worse than down. A dead service fails fast with connection refused. A slow one keeps my resources. Say Payment goes from 100 ms to 10 seconds. My Order API has a limited number of threads, connections and memory. At 100 requests per second, 10 seconds of waiting means about 1,000 requests in flight, all stuck on Payment. Soon Order API cannot serve anything, even health checks or product browsing, and the services that call Order start hanging too. That is a cascading failure. My defenses, in layers. A timeout on every call, so I give up quickly. A bulkhead, so Payment can only use a limited number of slots. A circuit breaker, so once Payment is clearly sick I stop calling it and fail fast. Retries only for transient errors, with backoff and jitter, and only if the call is idempotent. A fallback where a degraded answer is honest. Load shedding and rate limits on my own side. And monitoring, since all of these hide failures."

**Why it's true:**
- Little's Law: concurrent requests = rate x latency. Latency jumps 100x, concurrency jumps 100x.
- The default `HttpClient` timeout is 100 seconds. With no explicit timeout, my own thread and socket limits become the failure point.
- Retries make it worse if not careful: a slow service gets 3x the load exactly when it is weakest.
- In my POC, slow Payment with a 2 s attempt timeout and 3 attempts failed the order after about 6.6 s. With 8 parallel orders and a bulkhead of 3, 5 were rejected in 30 to 100 ms, and Payment got 9 calls instead of 24.

```csharp
// POC pipeline, outside to inside: bulkhead, retry, breaker, attempt timeout
paymentClientBuilder.AddResilienceHandler("payment", pipeline =>
{
    pipeline.AddConcurrencyLimiter(permitLimit: 3, queueLimit: 0);
    pipeline.AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 2, UseJitter = true,
        BackoffType = DelayBackoffType.Exponential, Delay = TimeSpan.FromMilliseconds(200) });
    pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions { FailureRatio = 0.5,
        SamplingDuration = TimeSpan.FromSeconds(30), MinimumThroughput = 5, BreakDuration = TimeSpan.FromSeconds(15) });
    pipeline.AddTimeout(TimeSpan.FromSeconds(2));
});
```

**Trap:** *"Why not just add more instances or threads?"* → "More capacity only delays the collapse, and it sends more load to the sick service. The fix is to bound how much I wait and how much I send."

**More:** [29_HTTP-Resilience-Intro](../../08_HTTP-Resilience/29_HTTP-Resilience-Intro.md) (the classic outage), [42_Interview-Angle](../../08_HTTP-Resilience/42_Interview-Angle.md). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs).

---

## 2. Why must every outbound call have a timeout, and how do you choose the value?

**Say it:**
"Because without one, a hung dependency holds my thread, connection and memory until the default, which for `HttpClient` is 100 seconds. At 100 requests per second that is about 10,000 stuck requests, and I fall over. Also, retry, breaker and fallback only trigger after a failure, and a call that never fails never triggers them. I choose the value from data, not a guess. I take the dependency's latency as seen from my service, over one or two weeks including peak, and set the per-attempt timeout at about 1.5 to 3 times its p99. If Payment p99 is 900 ms, I use 2 seconds. Then the total is attempts times the per-attempt value plus backoff, and it must be less than my caller's timeout. Timeouts shrink as you go deeper: gateway 10 s, order 8 s, payment total 7 s, attempt 2 s. And I pass the `CancellationToken`, so if the user leaves, the outbound call is cancelled."

**Why it's true:**
- Three kinds: connect timeout (1 to 3 s), per-attempt timeout, and total timeout across retries.
- If the caller times out first, the callee keeps working for nobody. Wasted work and duplicate side effects.
- Different value per dependency and per operation. An export call may need 30 s and uses a separate client.
- If p99 is 20x p50, the dependency is spiky. I investigate it, not just raise the timeout.
- Alert on timeout rate per dependency, and review values after releases.
- Real code: my EC.Api sets Redis `ConnectTimeout = 1000` and `AsyncTimeout = 500` ms in [Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs), so a slow cache cannot hold a request. In the POC, the attempt timeout is 2 s for Payment and 1 s for the non-critical recommendations service.
- Honest limit: the POC has an attempt timeout but no total timeout, which my notes recommend (about 7 s). With a `429` plus `Retry-After: 5` the retry waited 5 s twice, about 10 s, which shows why a total timeout is needed.

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(c =>
{
    c.BaseAddress = new Uri("https://payment");
    c.Timeout = TimeSpan.FromSeconds(10);              // outer safety net, default is 100 s
})
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler { ConnectTimeout = TimeSpan.FromSeconds(1) })
.AddResilienceHandler("pay", b => b.AddTimeout(TimeSpan.FromSeconds(2)));   // per attempt

await client.GetAsync(url, cancellationToken);          // flows the caller's cancellation
```

**Trap:** *"Gateway timeout is 5 s. Order retries Payment 3 times at 3 s each. What is wrong?"* → "Total 9 s is bigger than 5 s. The gateway already gave up while Order keeps working for nobody."

**More:** [30_Timeouts](../../08_HTTP-Resilience/30_Timeouts.md) (how to calculate, worked example). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs), [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs).

---

## 3. 🔥 Retry with exponential backoff and jitter: why jitter?

**Say it:**
"Retry fixes short glitches, so I wait before the next try. Exponential backoff means the wait grows, say 200 ms, 400 ms, 800 ms, which gives the dependency room to recover. But backoff alone has a flaw. If 1,000 clients all failed at the same moment, they all wait exactly 200 ms and all come back at the same moment, then again at 400 ms. The retries arrive in synchronised waves, a thundering herd, and can knock down a service that was recovering. Jitter adds randomness to each wait, so the retries spread out over time and the load is smooth. So backoff controls how fast the load drops, and jitter breaks the synchronisation."

**Why it's true:**
- A common formula is full jitter: `sleep = random(0, min(cap, base * 2^attempt))`. It spreads clients over the full window. Polly's `UseJitter = true` randomises the delay for you.
- Jitter also helps when many clients' timers start from the same trigger, like a breaker closing, a deploy, or a cache expiry.
- Cap the delay and the number of attempts, usually 2 to 3 retries. More is rarely useful.
- If the server sends `Retry-After`, honour it, with jitter on top.
- Same idea works for deadlock retries and message retries.

```csharp
pipeline.AddRetry(new HttpRetryStrategyOptions
{
    MaxRetryAttempts = 2,
    Delay = TimeSpan.FromMilliseconds(200),
    BackoffType = DelayBackoffType.Exponential,
    UseJitter = true,                 // spreads the herd
    ShouldRetryAfterHeader = true     // 429/503 Retry-After wins
});
```

**Trap:** *"Is jitter only for the client's benefit?"* → "No, it protects the server. Without it I turn one blip into repeated spikes on a service that is trying to recover."

**More:** [32_Backoff-And-Jitter](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md), [31_Retry](../../08_HTTP-Resilience/31_Retry.md). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs) (retry block).

---

## 4. When is retrying dangerous? (retry storms, non-idempotent calls)

**Say it:**
"Two main dangers. First, non-idempotent calls. If a `POST /payments` succeeds but the response is lost, a retry charges the customer twice. I cannot tell 'request never arrived' from 'worked but the response was lost'. In my POC, with the Payment API set to `drop` mode, one order made 3 payments. Second, retry storms. If every layer retries 3 times, load multiplies exactly when the dependency is sick. 3 attempts means 3x the traffic, and with layers it is much more. So I retry only transient errors like 503, 429, timeouts and connection failures, never permanent ones like 400 or 404. I use backoff with jitter, a small attempt count, a total timeout, and a circuit breaker so retries stop when the service is clearly down. And for writes I retry only with an idempotency key."

**Why it's true:**
- By spec, GET, PUT, DELETE are idempotent, POST and usually PATCH are not. Polly's `HttpRetryStrategyOptions` retries all methods by default, so I must turn it off for POST without a key, or use the option that disables retry for unsafe methods (*verify* the exact helper name in your package version).
- Measured in my POC: in `503` mode every order made 3 calls to Payment, a 3x amplification factor. After 5 failures the breaker opened and later orders failed in about 20 ms.
- A retry budget caps retries as a share of traffic, for example no more than 10% extra calls. This is a design option, Polly's built-in handler does not do it by itself.
- Retrying 4xx wastes load and never succeeds. Retrying 5xx and 429 needs backoff.

```csharp
ShouldHandle = args => ValueTask.FromResult(
    args.Outcome.Result?.RequestMessage?.Method != HttpMethod.Post ||
    args.Outcome.Result.RequestMessage.Headers.Contains("Idempotency-Key"));
```

**Trap:** *"The call has a timeout, so I know it failed. Retry is safe, right?"* → "No. A timeout means I do not know. The server may have finished the work."

**More:** [33_Idempotency-And-Safe-Retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md), [31_Retry](../../08_HTTP-Resilience/31_Retry.md). Code: [ChaosActionFilter.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosActionFilter.cs) (`Drop` mode: work done, connection cut), [PaymentsController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Controllers/PaymentsController.cs).

---

## 5. Circuit breaker states and what it protects. What are good threshold settings?

**Say it:**
"A circuit breaker watches recent calls to one dependency. Closed is normal: calls pass and it counts failures. When the failure ratio in a time window crosses a threshold, it opens: calls fail instantly without touching the dependency, for a break duration. After that it goes half-open and lets a probe call through. If the probe succeeds, it closes. If it fails, it opens again. It protects two things. My service, because I stop wasting threads and time on a dead call. And the dependency, because it gets quiet time to recover instead of a flood. Settings I start with: a failure ratio around 50%, a sampling window of 30 seconds, a minimum throughput so one failure out of two calls does not trip it, for example 20 calls in production, and a break duration of 15 to 30 seconds. Then I tune from real traffic."

**Why it's true:**
- Minimum throughput matters. 1 failure of 2 calls is 50%, but it is not enough data.
- What counts as a failure: timeouts, connection errors, 5xx, and I may count 429. Not 4xx caused by client mistakes.
- One breaker per dependency (or per endpoint or tenant if behaviour differs). One shared breaker would block healthy calls.
- Placement: inside retry, so each attempt is counted, and outside the attempt timeout, so it sees timeouts as failures.
- Failure mode: flapping, where it opens and closes repeatedly, usually from thresholds too tight or an unstable dependency.
- Honest note: my POC used demo values (minimum 5 calls, 15 s break) so it is easy to trigger. Production values are higher and come from traffic.
- Callers must handle `BrokenCircuitException`. In my POC `PaymentClient` maps it to one clear `PaymentFailedException` with reason `CircuitOpen`.

```csharp
pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
{
    SamplingDuration = TimeSpan.FromSeconds(30),
    MinimumThroughput = 20,     // production-style; POC used 5
    FailureRatio = 0.5,
    BreakDuration = TimeSpan.FromSeconds(30)
});
```

**Trap:** *"Breaker is open and orders fail. Is that a bug?"* → "No, it is the design: fail fast. The question is whether I have a fallback, a queue or a clear message for the user."

**More:** [34_Circuit-Breaker](../../08_HTTP-Resilience/34_Circuit-Breaker.md) (settings table). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs), [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs).

---

## 6. Bulkhead: what does it isolate and how do you implement it in .NET?

**Say it:**
"A bulkhead is named after the compartments in a ship. It isolates resources per dependency, so one slow dependency can use only its own share of my threads, connections or concurrent calls, and cannot drain the pool the others need. In .NET with Polly v8 I use a concurrency limiter in the pipeline. I cap how many calls to Payment can be in flight and set the queue to zero or small, so extra calls are rejected immediately. I size it with Little's Law: concurrent calls equals request rate times normal latency, then about double for headroom. 50 requests per second at 100 ms is about 5 concurrent, so a limit near 10. When Payment becomes slow, the 10 slots fill and the rest are rejected quickly instead of piling up."

**Why it's true:**
- Where it sits: outside the retry, so one logical order uses one slot, however many attempts it makes. That is how my POC is set up.
- Rejection throws `RateLimiterRejectedException`. My `PaymentClient` maps it to reason `BulkheadFull`, so the caller can return a clean error or degrade.
- Other isolation forms: separate `HttpClient` per dependency with its own connection limit, separate queues or worker pools for slow jobs, and per-tenant partitions.
- Bulkhead vs breaker: the bulkhead limits how much of a sick dependency I use right now, the breaker stops calling it after a pattern of failures. They work together.
- Real demo numbers: limit 3, 8 parallel orders, slow Payment: 3 accepted, 5 rejected in 30 to 100 ms. The demo value 3 is not a production value.
- Trade-off: a limit too low rejects healthy traffic. Alert on rejections.

```csharp
pipeline.AddConcurrencyLimiter(permitLimit: 10, queueLimit: 0);

// Separate client = separate pool and pipeline
services.AddHttpClient<IRecommendationClient, RecommendationClient>()
        .AddResilienceHandler("recommendation", p => p.AddTimeout(TimeSpan.FromSeconds(1)));
```

**Trap:** *"Why queue limit 0?"* → "A queue just moves the waiting. Waiting requests still hold my resources and add latency. I prefer to reject immediately."

**More:** [35_Bulkhead-Isolation](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md) (Little's Law sizing). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs) (step 4), [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs).

---

## 7. 🔥 How do you make `POST /payments` safe to retry? (idempotency key design, storage, expiry, same key with different body)

**Say it:**
"I use an idempotency key. The client generates a unique key, a GUID, once per business operation, and sends it on every attempt including retries, in an `Idempotency-Key` header. On the server I keep a table with a unique index on the key. First I reserve the key by inserting a row marked in-progress, and the unique index guarantees only one of two parallel requests wins. The other gets 409. Then I do the work, and store the response against the key. A retry with the same key returns the stored response and does not charge again. If the same key arrives with a different body, I compare a hash of the request and return 422, because that is a client bug. I keep keys for 24 hours to 7 days, longer than the longest realistic retry window, and I scope the key by tenant or user and path. When the key row and the payment are in the same database, I save them in one transaction, so a failure rolls back both."

**Why it's true:**
- Save-before vs save-after: save-after has a gap when two identical requests arrive at the same instant. Save-before closes it with the unique index, but a failed attempt must not leave the key stuck in progress. One transaction fixes that automatically, since a rollback removes the key.
- External side effect (a real card network) cannot be rolled back. Production systems store progress steps on the key row and resume, so a retry continues where it stopped. Also pass the key to the downstream provider where it supports one.
- Stripe-style semantics: replay the first result for a key, even if it was a failure. A new business attempt uses a new key. A network error or timeout means retry with the same key.
- A natural unique business key (`OrderId`) with a unique index is a permanent backstop even after the key expires.
- Retention trade-off: a retry after the TTL is treated as a new request. So TTL must outlive the retry window, and I reconcile payments separately.
- In my POC, this is not coded, on purpose. What it shows is the problem: `drop` mode plus retry gave 1 order and 3 payments. The notes describe the fix: Order API sends `Idempotency-Key: <orderId>`, where the `orderId` GUID is created before the first attempt.

```csharp
public class IdempotencyRecord
{
    public string Key { get; set; } = default!;        // part of unique key
    public string Scope { get; set; } = default!;      // tenant/user + method + path
    public string RequestHash { get; set; } = default!;
    public int? StatusCode { get; set; }                // null = in progress
    public string? ResponseBody { get; set; }
    public DateTime CreatedUtc { get; set; }
    public DateTime ExpiresUtc { get; set; }
}
// modelBuilder.Entity<IdempotencyRecord>().HasKey(x => new { x.Scope, x.Key });

await using var tx = await db.Database.BeginTransactionAsync(ct);
db.Idempotency.Add(new IdempotencyRecord { Key = key, Scope = scope, RequestHash = hash, ... });
try { await db.SaveChangesAsync(ct); }                       // unique violation if a parallel request won
catch (DbUpdateException ex) when (ex.InnerException is SqlException { Number: 2627 or 2601 })
{
    return await ReplayOrConflictAsync(key, scope, hash, ct);   // same hash: stored response or 409; else 422
}

var payment = await charger.ChargeAsync(body, ct);
db.Payments.Add(payment);
record.StatusCode = 200; record.ResponseBody = JsonSerializer.Serialize(payment);
await db.SaveChangesAsync(ct);
await tx.CommitAsync(ct);                                    // key + payment + response, atomically
```

```csharp
// Client: key created ONCE, outside the retry pipeline
var key = orderId.ToString();
var req = new HttpRequestMessage(HttpMethod.Post, "payments") { Content = JsonContent.Create(body) };
req.Headers.Add("Idempotency-Key", key);
await httpClient.SendAsync(req, ct);                         // resilience handler may retry, same key
```

**Trap:** *"Same key, different amount. What do you return?"* → "422 (or 409), never the stored result and never a new charge. The client reused a key by mistake."

**More:** [33_Idempotency-And-Safe-Retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md) (save before or after, generic middleware, retention and TTL). Inbox/idempotent consumer: [Messaging notes](../../07_Messaging/). Code that shows the problem: [InMemoryPaymentStore.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Payments/InMemoryPaymentStore.cs), [PaymentsController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Controllers/PaymentsController.cs).

---

## 8. Policy order in a Polly pipeline (timeout, retry, breaker): does order matter?

**Say it:**
"Yes, a lot. In Polly v8 the order I add strategies is outside to inside. My order is: fallback outermost, then bulkhead or rate limiter, then an optional total timeout, then retry, then circuit breaker, then the per-attempt timeout innermost next to the real call. Reasons: the fallback must catch everything, including rejections and open circuits. The bulkhead sits outside retry so one request takes one permit, not one per attempt. The total timeout caps the whole operation including retries. Retry is outside the breaker so every attempt passes through it, and an open circuit fails fast. The breaker is outside the attempt timeout so it sees timeouts as failures and can open. The attempt timeout is innermost so each try is bounded. A wrong order gives silent bugs, like a breaker that never opens because timeouts happen outside it."

**Why it's true:**
- Retry inside the breaker would hide failures from it until the retries end, so counts are wrong.
- Per-attempt timeout outside retry becomes a total timeout, and one slow try kills all retries.
- Example with 2 s attempts, 3 attempts: about 6.6 s to fail with backoff. The breaker records each timeout, and later calls fail instantly.
- `AddStandardResilienceHandler()` in `Microsoft.Extensions.Http.Resilience` gives a ready pipeline in a sensible order (rate limiter, total timeout, retry, breaker, attempt timeout). Its defaults are sensible but generic, I think they are around: total 30 s, attempt 10 s, 3 retries, so *verify* them and set my own per dependency.
- My POC order is bulkhead, retry, breaker, attempt timeout, and a separate pipeline for recommendations with a fallback and 1 s timeout. It has no total timeout, which I would add.

```csharp
paymentClientBuilder.AddResilienceHandler("payment", p =>
{
    // outside -> inside
    p.AddFallback(/* only if a safe default exists */);
    p.AddConcurrencyLimiter(10, 0);
    p.AddTimeout(TimeSpan.FromSeconds(7));          // total
    p.AddRetry(/* ... */);
    p.AddCircuitBreaker(/* ... */);
    p.AddTimeout(TimeSpan.FromSeconds(2));          // per attempt
});
```

**Trap:** *"Where do you put the fallback for payments?"* → "I do not give a fake fallback for a charge. I return a clear failure, or queue the order. See the fallback question."

**More:** [38_Combining-Policies-Pipeline-Order](../../08_HTTP-Resilience/38_Combining-Policies-Pipeline-Order.md). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs) (comments explain each position).

---

## 9. 429 and `Retry-After`: how should a client behave and what should your server do under overload (load shedding)?

**Say it:**
"`429 Too Many Requests` means 'you are over your limit', and `Retry-After` says how long to wait. A good client treats 429 and 503 as transient, honours `Retry-After`, adds jitter, never retries instantly, and caps the total wait. It also lets the circuit breaker count them, so the whole service backs off. On the server, rate limiting is fairness per client: each tenant or user gets a quota, and I return 429. Load shedding is different. It protects the whole server when total load is too high: I reject early and cheaply, usually with 503, before doing expensive work, instead of queueing until everything is slow. I keep queue limits at zero or small, shed low-priority traffic first, never shed health checks or critical operations, and often do it at the gateway. Rejecting 20% fast is better than serving 100% at 30 seconds."

**Why it's true:**
- Why reject: a request in a queue still holds memory and a connection, and by the time it is served the client has often timed out. Work done for nobody.
- `Retry-After` can be seconds or an HTTP date. In my POC, `429` with `Retry-After: 5` made the retry wait 5 s twice, about 10 s total. So a wait cap or total timeout is needed on the client.
- In ASP.NET Core `AddRateLimiter` has fixed window, sliding window, token bucket and concurrency limiters. The partition key decides fairness: IP, user, tenant.
- Real code: my API gateway applies a fixed-window limiter per client IP and sets `Retry-After` on rejection ([Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)). It sets the header to the window length, which is a simple value, not a calculated remaining time.
- Per-instance limits multiply with replicas. Exact limits need a shared store such as Redis, or the gateway.

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(_ =>
        RateLimitPartition.GetConcurrencyLimiter("global",
            _ => new ConcurrencyLimiterOptions { PermitLimit = 200, QueueLimit = 0 }));   // shed above 200 in flight
    o.OnRejected = (ctx, ct) =>
    {
        ctx.HttpContext.Response.StatusCode = StatusCodes.Status503ServiceUnavailable;
        ctx.HttpContext.Response.Headers.RetryAfter = "5";
        return ValueTask.CompletedTask;
    };
});
```

**Trap:** *"429 or 503?"* → "429 says 'you specifically are too fast', 503 says 'the server is overloaded'. Clients treat both as retry-later."

**More:** [37_RateLimiter-LoadShedding-429](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [14_RateLimiting](../../04_APIs-And-Realtime/14_RateLimiting.md). Code: [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs), [ChaosActionFilter.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosActionFilter.cs) (`Http429` mode).

---

## 10. Fallback: when is a fallback response correct and when is it lying to the user?

**Say it:**
"A fallback is a degraded but honest answer when the real one fails. It is correct for non-critical, read-only data where a default is still true enough: popular products instead of personalised recommendations, a cached copy marked as possibly stale, or a feature that is simply hidden. It is lying when it makes the user believe something happened that did not. For example returning 'payment successful' or a default balance of 0 when the bank call failed, or showing a stale stock count as live and letting the user buy. For writes and money, the honest fallback is a clear error, or accepting the request as 'pending' and finishing it later through a queue, and telling the user that. Two rules: always log and count fallbacks, so a real outage cannot hide behind them, and never cache the fallback as if it was the real answer."

**Why it's true:**
- In my POC, the recommendation client is wrapped with Polly's `AddFallback`. When it fails or times out, it returns a default list with HTTP 200 in about 0.05 s (503) or 1.2 s (slow, after the 1 s timeout). The caller never sees a failure, so the `OnFallback` log is the only trace. That is why the POC logs a warning with the reason.
- The Payment client has no fallback on purpose: it returns a mapped failure, and the order returns 502 with a reason.
- Alert when the fallback rate stays high, for example above 5% for 5 minutes (illustrative threshold).
- Where possible, tell the client it is degraded, with a flag or header, so the UI can show 'showing popular items'.

```csharp
pipeline.AddFallback(new FallbackStrategyOptions<HttpResponseMessage>
{
    ShouldHandle = new PredicateBuilder<HttpResponseMessage>()
        .Handle<HttpRequestException>().Handle<TimeoutRejectedException>()
        .HandleResult(r => !r.IsSuccessStatusCode),
    FallbackAction = _ => Outcome.FromResultAsValueTask(new HttpResponseMessage(HttpStatusCode.OK)
        { Content = JsonContent.Create(new[] { "Popular: USB-C cable" }) }),
    OnFallback = args => { logger.LogWarning("Recommendations fallback used"); return default; }
});
```

**Trap:** *"Should Order return 'success' if Payment is down so the customer is not annoyed?"* → "No. That is lying. I can accept the order as pending payment and tell the customer, which is honest and still keeps the sale."

**More:** [36_Fallback](../../08_HTTP-Resilience/36_Fallback.md) (types and when not to use), [39_DotNet-Implementation-POC](../../08_HTTP-Resilience/39_DotNet-Implementation-POC.md) (step 5). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs) (recommendation pipeline), [RecommendationClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Recommendations/RecommendationClient.cs), [RecommendationsController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Controllers/RecommendationsController.cs).

---

## 11. How do you test that your resilience works without waiting for a real outage?

**Say it:**
"Resilience code only runs when something is broken, so I test it with fault injection: make the dependency misbehave on purpose and check what my service does. In my POC the fake Payment API has a chaos switch: slow, drop, flaky, 503 and 429. I run scenarios against it: flaky Payment, and the order still succeeds on retry; slow Payment, and I give up after the timeout; repeated 503s and the breaker opens; parallel orders and the bulkhead rejects the extra ones. And just as important, what must not happen: a 400 should be called once, not retried. I always assert how many calls reached the dependency, not only the final status, because a successful order can hide 3 calls. For automation I would use `WebApplicationFactory` with a fake handler or WireMock.NET, with short timings in test config. In staging I can use Toxiproxy or game days, and chaos in production only after observability is in place."

**Why it's true:**
- Regression risk: next month someone sets `MaxRetryAttempts = 0`, removes the breaker, or starts retrying 400s. Nobody re-runs manual scenarios, so a test needs to catch it.
- Use short values in tests (100 ms timeout, 1 s break), taken from configuration, so tests are fast. Do not make the pipeline values hard-coded.
- Honest scope: in my POC the manual chaos scenarios are done. The automated test project is empty on purpose, and WireMock or Polly chaos strategies are not built. Polly v8 includes chaos strategies for injecting faults and latency, *verify* the package and API in your version.
- Also test the idempotency path: send the same key twice, concurrently, and check one charge.

```csharp
// Automated idea: a handler that fails twice then succeeds, and counts calls
public sealed class FlakyHandler : DelegatingHandler
{
    public int Calls;
    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage r, CancellationToken ct)
        => Task.FromResult(new HttpResponseMessage(++Calls <= 2 ? HttpStatusCode.ServiceUnavailable : HttpStatusCode.OK));
}
// Assert: response is 200, handler.Calls == 3. Another test: 400 response, handler.Calls == 1.
```

**Trap:** *"Why not just mock `IPaymentClient`?"* → "That bypasses the HTTP pipeline, which is exactly where the resilience lives. I fake the handler or server below it."

**More:** [41_Testing-Resilience](../../08_HTTP-Resilience/41_Testing-Resilience.md). Code: [ChaosActionFilter.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosActionFilter.cs), [ChaosMode.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosMode.cs), [Demo.OrderApi.http](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Demo.OrderApi.http).

---

## 12. 🧠 Your retries are layered (client, gateway, service). Why is that a disaster?

**Say it:**
"Because retries multiply. If the client retries 3 times, the gateway retries 3 times, and the service retries its database or downstream 3 times, one user action can become 27 calls at the bottom. And it happens exactly when the bottom is already struggling, so I turn a small problem into a retry storm that keeps it down. It also breaks timeouts: the outer layer gives up while the inner layers keep retrying for nobody. And retried writes can duplicate. My rule: retry at one layer only, normally the layer closest to the failing call that knows if the operation is idempotent, and the other layers fail fast. I propagate a deadline so inner layers know the remaining time, use a retry budget to cap extra traffic, and make sure total timeouts shrink as you go deeper. Backoff with jitter, and a breaker at the same layer, so retries stop when the dependency is clearly down."

**Why it's true:**
- Amplification is multiplicative: 3 x 3 x 3 = 27. Add 2 retries per layer (3 attempts) and it is still 27.
- Hard to see: each team added a reasonable retry in their own code. Only a trace across layers shows it. A map of 'who retries what' per dependency is part of design review.
- Service meshes and gateways may retry on their own. Check their config, and disable duplicates, especially for POST.
- Signal back: when the inner layer is overloaded, return 429 or 503 with `Retry-After`, and outer layers must not retry blindly.
- Measure the amplification factor: calls reaching the dependency divided by user operations. My POC measured 3x with one layer in `503` mode.
- Same idea in messaging: broker redelivery plus handler retry plus saga retry.

**Trap:** *"Then should nobody retry?"* → "One layer retries, with a budget. The others propagate errors quickly. I decide the layer by who knows the operation is safe to repeat."

**More:** [42_Interview-Angle](../../08_HTTP-Resilience/42_Interview-Angle.md) (retry storm card, traps), [31_Retry](../../08_HTTP-Resilience/31_Retry.md), [40_Observability-Of-Resilience](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md) (amplification factor). Gateway layer: [13_ApiGateway](../../04_APIs-And-Realtime/13_ApiGateway.md).

---

## 13. What do you monitor to know a circuit breaker is opening too often?

**Say it:**
"Resilience patterns hide failures, so I have to watch them directly. For the breaker I track its state over time, closed, half-open or open, the number of state changes, and the total time spent open. Opening once for 30 seconds during a real outage is the breaker working. Opening many times an hour is flapping, which means bad thresholds or an unstable dependency. Next to that: the retry rate and the amplification factor, timeout rate with attempt latency against the timeout value, rejections from the bulkhead or the open breaker, and fallback usage. The top-level signal is the user-facing success rate and p99, including retries. I page on that SLO, and use the breaker, retry and fallback metrics to find the reason. Example alerts: breaker open more than 2 minutes, many state changes in 10 minutes, retry ratio above 10% for 5 minutes, fallback above 5%. These numbers are illustrative and I tune them."

**Why it's true:**
- Polly v8 and `Microsoft.Extensions.Http.Resilience` publish a .NET meter called `Polly`. In my POC probe I saw `resilience.polly.strategy.events` (counter) and two histograms, `resilience.polly.strategy.attempt.duration` and `resilience.polly.pipeline.duration`.
- Honest limit: in my POC I tried to publish them through `prometheus-net` and it did not work, so only runtime metrics and log lines are done, no Prometheus dashboard or alert rules. The standard path I would use is OpenTelemetry: `AddMeter("Polly")` plus a Prometheus exporter.
- The strategy events counter tags the strategy and event name, so breaker opened, closed and half-open can be counted. The exact event names come from Polly docs, *verify* in your version.
- Log the reason on every failure, with correlation id. My POC logs `Reason: CircuitOpen`, `BulkheadFull`, `Timeout`, `PaymentError`.
- If the breaker opens often with a healthy dependency, the likely cause is a timeout too tight (attempt p99 close to the timeout), or `MinimumThroughput` too low.

```csharp
// The standard way (not built in my POC): export Polly's meter via OpenTelemetry
builder.Services.AddOpenTelemetry().WithMetrics(m => m
    .AddMeter("Polly")
    .AddPrometheusExporter());
app.MapPrometheusScrapingEndpoint();
```

**Trap:** *"All orders succeed, breaker is rarely open, but 40% of calls are retried. Fine?"* → "No. The dependency is sick and retries are hiding it and adding load. The retry rate is the early warning."

**More:** [40_Observability-Of-Resilience](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md) (what to monitor, what Polly publishes, alerts). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs) (`MapMetrics`, logs with reasons), [OrdersController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Controllers/OrdersController.cs). SLO background: [Observability notes](../../09_Observability/).

---

## 14. `HttpClient` misuse: socket exhaustion and DNS changes. How does `IHttpClientFactory` help?

**Say it:**
"There are two opposite mistakes. If I create a new `HttpClient` per request and dispose it, each one opens its own connections, and closed sockets stay in TIME_WAIT for a while. Under load I run out of ports, and get `SocketException` errors: that is socket exhaustion. If I instead keep one static `HttpClient` forever to avoid that, the connections live forever and never see DNS changes, so after a failover or a blue-green deployment I keep calling the old IP. `IHttpClientFactory` solves both. It pools and reuses the underlying `HttpMessageHandler` and recycles it after a lifetime, by default 2 minutes, so connections are reused but DNS is refreshed. It also gives me named and typed clients and a single place to add resilience handlers, headers, and logging. A modern alternative is a long-lived `HttpClient` with `SocketsHttpHandler` and a `PooledConnectionLifetime` set."

**Why it's true:**
- Disposing `HttpClient` does not release sockets immediately. They are in TIME_WAIT, about 4 minutes on Windows by default (*verify* per OS).
- Typed clients, as in my POC (`AddHttpClient<IPaymentClient, PaymentClient>`), are transient, and they get a handler from the pool. A typed client must not be captured by a singleton for longer than the handler lifetime. If it must be, inject `IHttpClientFactory` and create clients when needed.
- Resilience is attached to the client builder: `AddResilienceHandler`. One registration, one pipeline per dependency, so each dependency gets its own timeout, breaker and limits.
- Set a connect timeout on `SocketsHttpHandler`, and keep `HttpClient.Timeout` as the outer safety net.
- Do not mutate shared `DefaultRequestHeaders` per request. Use `HttpRequestMessage` headers, which matters for the `Idempotency-Key`.

```csharp
// Factory: pooled handlers, DNS refresh, typed client, resilience in one place
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(c => c.BaseAddress = new Uri(baseUrl))
    .ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
    {
        PooledConnectionLifetime = TimeSpan.FromMinutes(2),   // recycle so DNS changes are picked up
        ConnectTimeout = TimeSpan.FromSeconds(1)
    })
    .AddResilienceHandler("payment", p => p.AddTimeout(TimeSpan.FromSeconds(2)));

// BAD: new client per call
using var c = new HttpClient();   // port exhaustion under load
```

**Trap:** *"Is a static `HttpClient` wrong then?"* → "Not if I set `PooledConnectionLifetime`. Static without a lifetime is what ignores DNS changes."

**More:** [30_Timeouts](../../08_HTTP-Resilience/30_Timeouts.md) (code with `ConfigurePrimaryHttpMessageHandler`), [39_DotNet-Implementation-POC](../../08_HTTP-Resilience/39_DotNet-Implementation-POC.md) (Way A and Way B registration). Code: [Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs) (typed clients), [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs). Named `AddHttpClient` clients elsewhere in the repo: [Demo.Worker Program.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs).

---

### Quick recall
Slow beats dead: threads pile up, so timeout, bulkhead, breaker, bounded retry, honest fallback, shed load, monitor. Timeout from p99 (1.5 to 3x), totals shrink as you go deeper, pass the `CancellationToken`. Jitter breaks synchronised retry waves. Retry only transient errors and idempotent calls, one layer, with a budget. Breaker: closed, open, half-open, 50% ratio, 30 s window, min throughput, per dependency. Bulkhead: concurrency limit sized by rate x latency, outside retry. Idempotency: key once per operation, reserve with a unique index, same key different body gives 422, TTL longer than retry window, one transaction. Order: fallback, bulkhead, total timeout, retry, breaker, attempt timeout. 429 plus `Retry-After`: honour with jitter and a cap, shed early on the server. Fallback is honest only for non-critical reads, and always logged. Test with fault injection and assert call counts. Layered retries multiply (3x3x3=27). Watch breaker state changes, retry rate, fallback rate and the user SLO. `IHttpClientFactory` pools handlers and refreshes DNS.

Next: Topic 22, Security Beyond Auth.
