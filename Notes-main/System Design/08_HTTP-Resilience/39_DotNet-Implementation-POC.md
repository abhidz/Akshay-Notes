# 39. HTTP Resilience: .NET Implementation (hands-on POC)

Code: `ResiliencePoc/Demo.OrderApi/` (Demo.OrderApi, Demo.PaymentApi, Demo.Tests). Status: in progress, one step at a time.

## The setup

```text
Client --POST /orders--> Order API (5058) --POST /payments--> Payment API (5073, fake, can fail on purpose)
```

| Project | Job |
| --- | --- |
| Demo.PaymentApi | Fake Payment service. A "chaos switch" makes it slow or failing, on demand |
| Demo.OrderApi | The caller. All resilience code lives here (on the one `AddHttpClient` registration) |
| Demo.Tests | Fault-injection tests (topic #13) |

### Chaos switch (only in the fake Payment API)
`POST http://localhost:5073/chaos?mode=ok|slow|503|429|drop`

| Mode | What Payment does | Pattern we test with it |
| --- | --- | --- |
| ok | Works normally | Baseline |
| slow | Waits 10 s, then works | Timeout, bulkhead |
| 503 | Returns Service Unavailable | Retry, breaker, fallback |
| 429 | Returns Too Many Requests + `Retry-After: 5` | Retry with Retry-After |
| drop | Saves the payment, then cuts the connection | Idempotency |

How it works: `ChaosController` writes the mode into `ChaosState` (singleton = one shared value for the whole app). `ChaosActionFilter` on `POST /payments` reads it and acts. `PaymentsController` knows nothing about chaos.

## Step 0: plain HttpClient, no protection

| Payment mode | Order API result |
| --- | --- |
| ok | 200 in about 0.2 s |
| slow | 200 but the user waited 10 s |
| 503 / 429 | 502 "Payment failed" (one failure = order fails) |
| drop | 502, but `GET /payments` shows the card WAS charged (needs idempotency) |

Note: Order API's 502 is its own answer ("I called another service and it failed"). The 503/429 text inside `detail` is what Payment answered to Order API. Two different layers, not a bug.

## Step 1: timeout (2 s)

```csharp
var paymentClientBuilder = builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["PaymentApi:BaseUrl"]!);
});

paymentClientBuilder.AddResilienceHandler("payment", pipeline =>
{
    pipeline.AddTimeout(TimeSpan.FromSeconds(2));   // Payment p99 is under 1 s
});
```

Result: `slow` now fails after 2.15 s instead of 10 s. Payment saved nothing (Order cancelled the call, Payment stopped waiting).

### How to test the timeout on its own (do this BEFORE adding retry)

Once retry is added, a timeout is no longer visible alone: Order API retries it, so one call shows 3 timeouts and takes about 6.6 s. So test the timeout in isolation first.

1. Start Payment API (5073) and Order API (5058). Pipeline has only `AddTimeout(2 s)`.
2. `POST http://localhost:5073/chaos?mode=ok`, then `POST http://localhost:5058/orders` with `{ "item": "Laptop", "amount": 500 }`. Expect 200 in about 0.2 s (the very first call after launch can take about 1 s: cold start).
3. `POST http://localhost:5073/chaos?mode=slow` (Payment waits 10 s), then `POST /orders` again.
4. Expect: **502 after about 2 s**, body `detail: "The operation didn't complete within the allowed timeout of '00:00:02'."`
5. `GET http://localhost:5073/payments` shows no new payment: Order cancelled the call and Payment stopped waiting.

Read the 502: `502` is Order API's own answer ("I called another service and it failed"). The 2 s timeout message in `detail` is the real reason.

Result table (timeout only, no retry):

| Payment mode | Without timeout | With 2 s timeout |
| --- | --- | --- |
| slow (10 s) | Order waits 10 s, then 200 | 502 after about 2.15 s |
| ok | 200 in about 0.2 s | 200 in about 0.2 s |

A timeout only stops you waiting too long. It does not make the payment succeed. Retry, breaker and fallback decide what happens next.

To test the timeout alone again later: temporarily comment out `pipeline.AddRetry(...)` in `Program.cs`, or watch the Order API log (3 timeout attempts for one order means retry is on).

Code design: `PaymentClient` turns `HttpRequestException` / `TimeoutRejectedException` into one `PaymentFailedException`. `OrdersController` catches only that, so adding more patterns never changes the controller.

## Two ways to add resilience (important)

### Way A: one rule for ALL HttpClients in the app

```csharp
builder.Services.ConfigureHttpClientDefaults(b => b.AddStandardResilienceHandler());
```

Every `HttpClient` gets the same settings. Good as a safe starting point so no client is left unprotected.

### Way B: a rule for ONE client (what we use)

```csharp
paymentClientBuilder.AddResilienceHandler("payment", pipeline =>
    pipeline.AddTimeout(TimeSpan.FromSeconds(2)));
```

`AddResilienceHandler` is attached to the builder returned by `AddHttpClient<IPaymentClient, ...>`, so only the Payment client gets it. Other clients (for example a future Inventory client) are not affected. The name `"payment"` is only a label for logs and metrics. The builder it is chained to decides which client gets it.

```text
PaymentClient   -> [ timeout 2 s ] -> Payment API
InventoryClient -> [ nothing     ] -> Inventory API   (needs its own handler, or Way A)
```

### Why one value for all clients is not enough

| Service | Normal speed (p99) | Good timeout |
| --- | --- | --- |
| Search | 50 ms | 300 ms |
| Payment | 800 ms | 2 s |
| Report export | 20 s | 30 s |

One 10 s rule for all: Search waits far too long, Payment makes the user wait, Report export fails while healthy. Set each timeout from that service's own p99.

Best practice: Way A as the default for everyone, then override with Way B for each client that needs tuned numbers.

## Step 2: retry + backoff + jitter

```csharp
paymentClientBuilder.AddResilienceHandler("payment", pipeline =>
{
    // Order we add = outside to inside: retry wraps the timeout.
    pipeline.AddRetry(new HttpRetryStrategyOptions
    {
        MaxRetryAttempts = 2,                         // 3 attempts in total
        Delay = TimeSpan.FromMilliseconds(200),       // 200 ms, then about 400 ms
        BackoffType = DelayBackoffType.Exponential,
        UseJitter = true,                             // random spread
        ShouldRetryAfterHeader = true                 // 429 + Retry-After: wait what the server says
    });
    pipeline.AddTimeout(TimeSpan.FromSeconds(2));     // now it limits EACH attempt
});
```

The timeout is now an **attempt timeout** because retry sits outside it. The default retry rules already retry timeouts, 5xx, 408, 429 and connection errors, and do not retry other 4xx.

New chaos mode for this step: `flaky` = Payment fails with 503 on every odd call and works on every even call (a short glitch).

Results (one `POST /orders` each):

| Payment mode | Order API result | Calls that reached Payment | Payments saved |
| --- | --- | --- | --- |
| ok | 200 in 0.6 s (first call, cold start) | 1 | 1 |
| flaky | **200 in about 0.15 to 0.2 s** (glitch hidden by the retry) | 2 | 1 |
| 503 always | 502 after about 0.3 s (3 attempts, all failed) | 3 | 0 |
| slow (10 s) | 502 after about 6.6 s (3 attempts x 2 s + backoff) | 3 | 0 |
| 429 + Retry-After: 5 | 502 after about 10 s (waited 5 s twice, the server's value) | 3 | 0 |
| drop | 502 after about 0.6 s | 3 | **3 (!)** |

What we learned:
- **flaky:** the user never sees the glitch. That is the whole point of retry.
- **503 always:** retries do not help when the service is really down, and Payment got 3x the calls. That is why we need the circuit breaker.
- **slow:** a user waits 6.6 s for an error. We need a **total timeout** (about 7 s) on the outside later.
- **429:** `ShouldRetryAfterHeader` made Order API wait the full 5 s each time (10 s in total), so the user waits long. Another reason for a total timeout.
- **drop:** the card was charged **3 times for one order**. The payment was saved, the answer was lost, and the retry sent it again. Retrying a POST is not safe without an idempotency key, so **step 6 (idempotency key) is not optional**.

## Caller side vs callee side

Timeout, retry and breaker are all added on the **caller** (Order API), not on the callee (Payment API). Payment does not know about them. So every caller can choose its own numbers for the same callee: Order API can use a 2 s timeout and 2 retries, while a Reporting service calling the same Payment API can use 30 s and no retry.

The callee protects itself differently: rate limiter and load shedding (429 / 503), see note 37.

## Step 3: circuit breaker

```csharp
pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
{
    SamplingDuration = TimeSpan.FromSeconds(30),   // look at the last 30 s
    MinimumThroughput = 5,                         // need at least 5 calls before judging (demo value, use 20+ for real)
    FailureRatio = 0.5,                            // 50% or more failed = open
    BreakDuration = TimeSpan.FromSeconds(15)       // stay open 15 s, then 1 test call
});
```

Pipeline order now (outside to inside): retry, circuit breaker, attempt timeout. The breaker is inside retry so **every attempt counts**, and outside the timeout so it **sees timeouts** as failures. `PaymentClient` also catches `BrokenCircuitException` (thrown when the circuit is open) and turns it into `PaymentFailedException`.

Test (Payment set to 503, then back to ok):

| Order | Order API result | Calls that reached Payment | State |
| --- | --- | --- | --- |
| 1 | 502 in about 0.8 s | 3 | closed (3 failures, below the minimum of 5) |
| 2 | 502 in about 0.4 s | 2 | **opens** after the 5th failure (3 + 2) |
| 3, 4 | 502 in about 20 ms | **0** | open: fails instantly, Payment gets no traffic |
| Payment set back to ok | | | |
| 5, 6 | 502 in about 20 ms | **0** | still open (15 s not over): good calls rejected too |
| wait 16 s | | | |
| 7 | 200 | 1 | half-open: test call succeeds, circuit closes |
| 8 | 200 | 1 | closed: normal |

Log line while open: `The circuit is now open and is not allowing calls.` (after 0 ms).

What we learned:
- Payment received **5 calls in total** instead of an endless stream, so it got room to recover.
- Retry does not retry an open circuit (0 calls, instant), so the user does not wait for backoff.
- Trade-off visible: orders 5 and 6 failed even though Payment had already recovered. That is the price of waiting for BreakDuration.
- Demo values are small so you can watch it. Real values come from traffic: more calls (20 to 100) before judging, break time 30 s or more.

## Step 4: bulkhead (concurrency limit)

```csharp
// Added FIRST, so it is the outermost layer: bulkhead, retry, breaker, attempt timeout.
pipeline.AddConcurrencyLimiter(permitLimit: 3, queueLimit: 0);
```

- At most **3 orders** may be in flight to Payment at the same time. The 4th is rejected immediately (`queueLimit: 0` = no waiting line).
- It is outside retry, so **one order uses one slot**, however many attempts it makes.
- `PaymentClient` also catches `RateLimiterRejectedException` (the exception Polly throws when the bulkhead is full) and turns it into `PaymentFailedException`.
- 3 is a demo value. Real value: calls per second x normal latency x about 2 (example: 100 req/s x 0.2 s = 20, so a limit of about 40).

Test: 8 orders sent at the same time.

| Payment mode | Result |
| --- | --- |
| ok (each call about 20 to 400 ms) | All 8 succeed (200). The bulkhead does not get in the way of normal traffic |
| slow | 3 orders hold their slots for about 6.4 s and fail on the timeout. The other **5 are rejected in 30 to 100 ms**: `The operation could not be executed because it was rejected by the rate limiter.` |

Payment received only 9 calls (3 orders x 3 attempts), not 24.

### How to test the bulkhead yourself

All other scenarios (timeout, retry, circuit breaker) can be tested one click at a time with `Demo.OrderApi.http` (scenarios 0 to 3, each request has its expected result in a comment). The bulkhead needs several requests at the same time. A `.http` file sends one per click, so scenario 4 only works if you click fast (VS Code REST Client allows that). The reliable way is PowerShell 7 (`pwsh`).

1. Stop both apps and start them again (Payment 5073, Order 5058) so they run the new code.
2. Fast Payment: `POST http://localhost:5073/chaos?mode=ok`, then run the script below. Expect all 8 lines `200` in a few ms.
3. Slow Payment: `POST http://localhost:5073/chaos?mode=slow`, then run the same script. Expect 3 orders `502` after about 6.4 s (timeout) and 5 orders `502` after about 50 ms with `rejected by the rate limiter`.
4. Reset: `POST http://localhost:5073/chaos?mode=ok`.

```powershell
1..8 | ForEach-Object -Parallel {
    $sw = [Diagnostics.Stopwatch]::StartNew()
    $r = Invoke-WebRequest -Uri http://localhost:5058/orders -Method Post `
         -ContentType 'application/json' -Body '{"item":"Laptop","amount":500}' -SkipHttpErrorCheck
    $detail = ($r.Content | ConvertFrom-Json).detail
    "order $_ -> $($r.StatusCode) in $($sw.ElapsedMilliseconds) ms  $detail"
} -ThrottleLimit 8
```

Tips:
- Run the slow test once, then wait about 15 s (or restart Order API) before running it again. The 3 slow orders make 9 failed attempts, so the **circuit breaker opens**, and a second run would show `The circuit is now open` for every order. That is the breaker, not the bulkhead.
- To see the bulkhead alone, comment out `AddCircuitBreaker` or change `permitLimit` and restart.

What it does and does not do (honest view):
- It **caps how much of our work can pile up on one slow dependency**, and the excess fails fast instead of waiting.
- It protects Payment from even more load, and protects memory and connections here.
- With async HttpClient, waiting calls do not block threads, so the "thread starvation" story is strongest for blocking calls or a small shared pool. The idea (every dependency gets its own share) is the same.
- Rejected callers need a **fallback** or a clear message, which is step 5.
- A bulkhead for ONE client only affects that client. Another client (Inventory, Search) would have its own limit.

Bulkhead vs breaker: the bulkhead is always on and limits concurrency. The breaker reacts to failures. In the slow test both worked together: the bulkhead rejected the extras, and the breaker saw the timeouts.

## Reading the logs: which protection stopped the call

Each pattern throws a different exception. `PaymentClient` has **one catch block per exception** and turns it into a `PaymentFailedException` with a `Reason`, so the log (and the response `detail`) says which one it was. The controller still catches only `PaymentFailedException`.

| Exception thrown by Polly / HttpClient | Reason in the log | Meaning |
| --- | --- | --- |
| `RateLimiterRejectedException` | `BulkheadFull` | Too many payments in progress, Payment was **not called** |
| `BrokenCircuitException` | `CircuitOpen` | Breaker is open, Payment was **not called** |
| `TimeoutRejectedException` | `Timeout` | Payment did not answer within 2 s |
| `HttpRequestException` | `PaymentError` | Payment answered with 5xx / 429, or the connection failed |

Log line: `Order {OrderId} failed after {ElapsedMs} ms. Reason: {Reason}. {Message}`

Example output:

```text
failed after 774 ms. Reason: PaymentError. ...503 (Service Unavailable)      <- Payment really failed
failed after 462 ms. Reason: CircuitOpen. Circuit breaker is open ...         <- breaker opened during this order
failed after 0 ms.   Reason: CircuitOpen. ...                                  <- breaker open, instant
failed after 2 ms.   Reason: BulkheadFull. Bulkhead is full ...                <- bulkhead rejected it
```

Important: the reason shows the **last** thing that happened to the order. With retry, an order can time out twice and then hit an open breaker on attempt 3, so its reason is `CircuitOpen` even though the earlier attempts were timeouts. To see every attempt, log each retry (topic #12, observability).

Quick guide: `0 to 100 ms` + `BulkheadFull` or `CircuitOpen` = Payment was never called. `Timeout` or `PaymentError` = Payment was called and failed.

## Step 5: fallback

We first built an application-level fallback in `OrdersController` (a method that mapped each `Reason` to a friendly message, status code and `Retry-After`). It was **removed again**, because the POC should use Polly's own fallback and not custom code. The controller is back to one simple `catch (PaymentFailedException)` that logs the reason and returns `502 Payment failed` with the reason text in `detail`.

What stays true:
- Payment is **critical**, so it has **no fallback**: a fake "payment successful" would be dangerous. It fails clearly (502) and the log says which protection stopped it (`PaymentError`, `Timeout`, `CircuitOpen`, `BulkheadFull`).
- After a timeout we do not know if the card was charged. Telling the user to just pay again could double charge. This is the same risk as `drop`, solved by the idempotency key (step 6).
- A real fallback belongs on **non-critical** calls, see step 5b.

Other fallback styles: empty or default value, cached data, a simple alternative (popular items), do it later through a queue. Always log and count fallbacks so they do not hide an outage.

### Step 5b: Polly's `AddFallback` on a non-critical call (recommendations)

Two ways to build a fallback, both valid:

| | Where it lives | Good for |
| --- | --- | --- |
| Application code (custom, tried and removed) | A method in the controller maps the failure to a response | Critical calls where the app must decide what to tell the user |
| Polly `AddFallback` (this step) | The HttpClient pipeline in `Program.cs`: Polly swaps the failed result for a default response before our code sees the failure | Non-critical calls where a default value is fine |

Polly is also what produces the failures for Payment (the bulkhead, breaker and timeout exceptions). For Payment we deliberately use no fallback.

What was added (inside the existing projects, it is a POC):
- `Demo.PaymentApi`: `GET /recommendations` returns `["Mouse","Keyboard","Monitor"]`, uses the same chaos switch.
- `Demo.OrderApi`: `IRecommendationClient` / `RecommendationClient` (no try/catch at all), `GET /recommendations`, and its own pipeline in `Program.cs`.

```csharp
recommendationClientBuilder.AddResilienceHandler("recommendation", (pipeline, context) =>
{
    var logger = context.ServiceProvider.GetRequiredService<ILogger<RecommendationClient>>();

    pipeline.AddFallback(new FallbackStrategyOptions<HttpResponseMessage>   // outermost
    {
        ShouldHandle = new PredicateBuilder<HttpResponseMessage>()
            .Handle<HttpRequestException>()
            .Handle<TimeoutRejectedException>()
            .HandleResult(response => !response.IsSuccessStatusCode),

        FallbackAction = _ => Outcome.FromResultAsValueTask(new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = JsonContent.Create(new[] { "Popular: USB-C cable", "Popular: Laptop sleeve", "Popular: Wireless mouse" })
        }),

        OnFallback = args =>   // never hide a fallback: always log it
        {
            var reason = args.Outcome.Exception?.GetType().Name ?? $"HTTP {(int)args.Outcome.Result!.StatusCode}";
            logger.LogWarning("Recommendations fallback used. Reason: {Reason}", reason);
            return default;
        }
    });

    pipeline.AddTimeout(TimeSpan.FromSeconds(1));   // not critical: do not wait long, no retry
});
```

This client has its own numbers (1 s timeout, no retry, no breaker), different from Payment: this is Way B (one pipeline per client).

Results (`GET /recommendations`):

| Payment/Recommendation mode | Result | Time | Log line |
| --- | --- | --- | --- |
| ok | 200 `["Mouse","Keyboard","Monitor"]` (live) | 55 ms | none |
| 503 | 200 default list | 100 ms | `fallback used. Reason: HTTP 503` |
| 429 | 200 default list | 50 ms | `Reason: HTTP 429` |
| slow | 200 default list | 1.2 s | `Reason: TimeoutRejectedException` |
| drop | 200 default list | 50 ms | `Reason: HttpRequestException` |

With chaos = 503, `POST /orders` (Payment) still gets a 502 error: no fake success for a critical call.

Interview line: fallback for non-critical calls = default or cached data through `AddFallback`. For critical calls = fail clearly. Always log and alert on fallbacks.

## Step 6: idempotency key (not coded, notes only)

Decision: we did **not** code this step. It is a lot of code for one idea, so the idea and the production approach are written in [33_Idempotency-And-Safe-Retries.md](33_Idempotency-And-Safe-Retries.md), section "Save the key BEFORE or AFTER the work? (industry approach)".

What the POC already proves (the problem): with `drop` mode, the payment is saved and the connection is cut, retry sends it again, and **one order creates 3 payments** (`GET /payments`).

The fix in one line: Order API sends `Idempotency-Key: <orderId>` on every attempt, and Payment returns the saved answer for a key it has already completed, instead of charging again. Production: reserve the key first (unique index) in the same database transaction as the payment.

## Still to do in the POC (optional)

| Item | Why |
| --- | --- |
| Total timeout (about 7 s) around the whole operation | Retry plus 429 `Retry-After` can make a user wait up to 10 s |
| Retry logging and metrics (topic #12) | See every attempt, not only the last reason |
| Automated tests in `Demo.Tests` (topic #13) | Flip chaos modes and assert the behavior |
