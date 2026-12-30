# 31. HTTP Resilience: Retry

## Problem
Many failures last only a moment: a dropped connection, a pod restarting, a brief 503 during deploy. Failing the user's request for a 200 ms glitch is a waste.

## What
Try the call again automatically, a limited number of times.

```
attempt 1 -> 503
attempt 2 -> 503
attempt 3 -> 200 OK   (user never noticed)
```

## Why
Short glitches are the most common failure. A retry hides them, so effective availability goes up with no user impact.

Example: a call fails 1% of the time because of glitches. With 3 attempts, all failing = 0.01 x 0.01 x 0.01 = 0.0001%. (Assumes failures are independent. If the service is truly down, retries do not help, see breaker.)

## What to retry, and what not

| Retry | Do NOT retry |
| --- | --- |
| Timeout | 400 Bad Request |
| Connection reset / refused (brief) | 401 / 403 |
| 502, 503, 504 | 404 |
| 429 (respect Retry-After) | 409 / 422 validation |
| 408 | Any non-idempotent call (POST payment) unless it has an idempotency key |

Rule: retry **transient** errors only. A permanent error will fail the same way every time.

### What is a transient failure
A **temporary** failure that goes away on its own in a short time. Same request a moment later will likely work.
- Dropped packet, connection reset
- Pod restarting / deploy, 503 for 2 s
- DB briefly overloaded, one call times out
- DNS hiccup

A **permanent** failure never changes with retries: 404 (item does not exist), 400 (invalid JSON), 403 (no permission).

### Full decision table: when to retry and when NOT to

| Situation | Retry? | Why |
| --- | --- | --- |
| Timeout (no response) | Yes | Service was slow or busy for a moment |
| Connection refused / reset | Yes | Network glitch, service restarting |
| 503 Service Unavailable | Yes | Overloaded or restarting, usually short |
| 502 Bad Gateway, 504 Gateway Timeout | Yes | Proxy could not reach the service for a moment |
| 408 Request Timeout | Yes | Server gave up waiting |
| 429 Too Many Requests | Yes, but wait for `Retry-After` | Rate limited. 429 is only ONE of the retryable codes |
| 500 Internal Server Error | Maybe | Glitch or real bug. Retry 1-2 times, only if idempotent |
| 400, 401, 403, 404, 409, 422 | **No** | Permanent: request, identity or state is wrong |
| Non-idempotent POST (payment, order create) | **No**, unless idempotency key | First try may have succeeded, retry = duplicate |
| Dependency is down for minutes | **No** (let breaker open) | Retries only add load |
| Caller's deadline already passed / cancelled | **No** | Nobody is waiting for the result |

Memory trick: **5xx + network problems = server's temporary trouble, retry. 4xx = your mistake, do not retry** (exceptions: 408, 429).
`HttpRetryStrategyOptions` default already does this: retries 5xx, 408, 429, timeout, `HttpRequestException`; skips other 4xx.

## Trade-offs (the dangers)

1. **Retry storm / amplification.** 3 retries = 4x traffic on a sick service. Example: 100 req/s becomes 400 req/s.
2. **Multiplication across layers.** Gateway retries 3x, Order retries 3x, Payment retries 3x = 3 x 3 x 3 = 27 calls to the bottom for 1 user request. **Retry at one layer only** (usually the closest to the failing call).
3. **Duplicates.** The first attempt may have succeeded but the response got lost. Retrying `POST /payments` can charge twice. Needs idempotency (#5).
4. **Latency.** 3 attempts x 2 s = 6 s for the user.
5. **Hides problems** if you do not log/metric retries.

## Good practice
- Max 2-3 attempts (not 10).
- Always combine with a timeout (#2), backoff + jitter (#4), and a breaker (#6).
- Optional: **retry budget**, e.g. retries may be at most 10% of total traffic, so storms cannot happen.
- Log each retry with attempt number, metric `retry_count`.

## C# (Polly v8)

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>()
.AddResilienceHandler("pay", b =>
{
    b.AddRetry(new HttpRetryStrategyOptions
    {
        MaxRetryAttempts = 2,                         // 3 attempts total
        Delay = TimeSpan.FromMilliseconds(200),
        BackoffType = DelayBackoffType.Exponential,   // 200ms, 400ms
        UseJitter = true,                             // see #4
        // default ShouldHandle: 5xx, 408, 429, HttpRequestException, timeout
    });
    b.AddTimeout(TimeSpan.FromSeconds(2));            // per attempt
});
```

## Interview one-liner
> "I retry only transient failures, 2-3 attempts, with backoff and jitter, at one layer only, and only for idempotent calls or calls with an idempotency key. Otherwise retries amplify outages and cause duplicates."

## Quick check
Gateway, Order, Payment each retry 3 times. One user request, Payment always fails. How many calls hit Payment? (4 x 4 x 4 = 64 if each layer does 1 + 3 attempts.)

Next: **#4 Backoff and jitter**.
