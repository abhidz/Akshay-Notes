# 38. HTTP Resilience: Combining Policies (Pipeline Order)

## Problem
We now know: timeout, retry, breaker, bulkhead, fallback, rate limiter. They are used **together**, and the **order** you stack them changes behavior. Wrong order can break the protection.

## Idea
Onion layers. The request goes through the outer layer first and reaches the dependency through the inner layer last. The response comes back the other way.

```text
Fallback                       (outermost: last line of defense)
   └ Bulkhead / Rate limiter    (reject early, before spending anything)
       └ Total timeout          (cap for the whole operation, all retries included)
           └ Retry              (try again on transient failure)
               └ Circuit breaker    (fail fast if the dependency is sick)
                   └ Attempt timeout    (cap for ONE try)
                       └ HTTP call to Payment
```

In Polly, the order you **add** strategies = outside to inside. `AddStandardResilienceHandler()` uses this order (fallback you add yourself).

## Why each sits where it does

| Position | Reason |
| --- | --- |
| Fallback outermost | Must catch everything: rejected calls, open circuit, timeouts, final failure |
| Bulkhead / rate limiter next | Reject early and cheaply. One permit per logical request, not per retry attempt |
| Total timeout outside retry | Caps the whole operation, so 3 retries cannot go beyond your budget |
| Retry outside breaker | Each attempt passes through the breaker. If circuit is open, call fails fast (by default retry does not retry an open circuit) |
| Breaker outside attempt timeout | Breaker must SEE timeouts as failures so it can open |
| Attempt timeout innermost | Limits each single try, next to the real call |

## Example with our numbers
- Attempt timeout 2 s, retries 2 (3 attempts), backoff about 0.2 s then 0.4 s, total timeout 7 s
- Breaker: opens at 50% failures, minimum 20 calls

Payment is slow (every call hits the 2 s timeout):

```text
Attempt 1: 2 s timeout -> breaker records failure
wait 0.2 s
Attempt 2: 2 s timeout -> breaker records failure
wait 0.4 s
Attempt 3: 2 s timeout -> failure -> after about 6.6 s the call fails
Fallback returns the default response
```

After enough failures the breaker opens. New requests then fail **instantly** and the fallback answers right away.

## What goes wrong with a bad order

| Wrong order | Result |
| --- | --- |
| Attempt timeout outside the breaker | Breaker never sees timeouts, never opens when the service is just slow |
| Retry outside the total timeout | Nothing limits the whole operation, user may wait very long |
| Bulkhead inside retry | Each retry takes a new permit, one request can use 3 slots |
| Fallback inside retry | Fallback "succeeds" on attempt 1, retries never run |
| Breaker outside retry | Breaker sees one result per whole operation, reacts slowly |

## C# (outermost first)

```csharp
.AddResilienceHandler("pay", b =>
{
    b.AddFallback(/* ... */);                                           // outermost
    b.AddConcurrencyLimiter(permitLimit: 40, queueLimit: 10);           // bulkhead
    b.AddTimeout(TimeSpan.FromSeconds(7));                              // total timeout
    b.AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 2,
        BackoffType = DelayBackoffType.Exponential, UseJitter = true });
    b.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions {
        SamplingDuration = TimeSpan.FromSeconds(30), MinimumThroughput = 20,
        FailureRatio = 0.5, BreakDuration = TimeSpan.FromSeconds(30) });
    b.AddTimeout(TimeSpan.FromSeconds(2));                              // attempt timeout, innermost
});
```

## Ready-made default

```csharp
.AddStandardResilienceHandler();   // rate limiter, total timeout, retry, breaker, attempt timeout
```

Defaults are roughly: concurrency limit 1000, total timeout 30 s, retry 3 attempts exponential + jitter, breaker 10% failures with at least 100 calls, attempt timeout 10 s. Good start. **Tune per dependency** (see note 30).

## Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Standard handler | Correct order, zero effort | Generic numbers, may not fit your dependency |
| Custom pipeline | Tuned per dependency | More code, easy to get order wrong |
| Many layers | Strong protection | Harder to debug (failure can come from any layer) |
| Same settings everywhere | Simple | Wrong for slow vs fast services |

## Interview one-liner
> "Order matters. Outside in: fallback, bulkhead, total timeout, retry, circuit breaker, attempt timeout. The breaker must wrap the attempt timeout to see timeouts, and the total timeout must wrap the retries to cap the whole operation. I start from the standard handler and tune it per dependency."

## Quick check
Why must the circuit breaker be outside the attempt timeout? (So it sees timeouts as failures and can open when the service is slow.)

Next: **#11 .NET implementation (HttpClientFactory, Polly v8)**.
