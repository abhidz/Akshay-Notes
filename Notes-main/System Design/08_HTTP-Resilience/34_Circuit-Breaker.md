# 34. HTTP Resilience: Circuit Breaker

## Problem
Payment is down for 5 minutes. Without a breaker every request still calls it, waits for the full timeout, then retries. Threads pile up, Payment gets extra load while trying to restart, the user waits seconds just to get an error.

## What
A circuit breaker watches recent calls. When too many fail, it **stops calling the dependency** for a while and fails instantly. Like the fuse in a house.

## Three states

```text
CLOSED --(failure ratio too high)--> OPEN --(break duration over)--> HALF-OPEN
  ^                                    |                                |
  |                       calls fail instantly,                         | lets a test
  |                       nothing sent to Payment                       | call through
  +------------------(test succeeds)-----------------------------------+
                       (test fails -> back to OPEN)
```

- **Closed:** normal, calls go through.
- **Open:** calls fail immediately (`BrokenCircuitException`), zero traffic to the dependency, so it can recover.
- **Half-open:** after the break duration, a probe call is allowed. Success = closed. Failure = open again.

## Settings (Polly) with example numbers

| Setting | Example | Meaning |
| --- | --- | --- |
| SamplingDuration | 30 s | Window of recent calls to look at |
| MinimumThroughput | 20 | Ignore the ratio until at least 20 calls happened |
| FailureRatio | 0.5 | Open if 50% or more of calls failed |
| BreakDuration | 30 s | Stay open this long before the probe |

MinimumThroughput matters: 1 failure out of 2 calls = 50%, but that is not enough data to trip.

## What counts as a failure
- Counts: timeouts, connection errors, 5xx, 429.
- Does not count: 400, 404 and other 4xx (caller's mistake, not a sick dependency).

## C# (Polly v8)

```csharp
.AddResilienceHandler("pay", b =>
{
    b.AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 2, UseJitter = true,
                                              BackoffType = DelayBackoffType.Exponential });
    b.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
    {
        SamplingDuration = TimeSpan.FromSeconds(30),
        MinimumThroughput = 20,
        FailureRatio = 0.5,
        BreakDuration = TimeSpan.FromSeconds(30)
    });
    b.AddTimeout(TimeSpan.FromSeconds(2));
});

try { return await _client.GetAsync(url, ct); }
catch (BrokenCircuitException) { return Fallback(); }   // or return 503
```

`AddStandardResilienceHandler()` already includes a breaker with conservative defaults (about 10% failure ratio, at least 100 calls, 30 s window, 5 s break).

## Scope: one breaker per dependency
Separate breaker for Payment, Email, Search. Email down must not block Payment. Per-host or per-endpoint breakers need care so one bad endpoint does not open the circuit for a healthy one.

## Industry
- Netflix Hystrix made it popular, Resilience4j replaced it in Java.
- Polly is the .NET standard.
- Envoy / Istio do it in the mesh ("outlier detection").

## Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Low failure ratio / short window | Trips fast | False trips on small blips |
| High threshold | Fewer false trips | Slow to protect |
| Long BreakDuration | More recovery time for the dependency | Stays unavailable after it recovered |
| Short BreakDuration | Quick recovery | Flapping open/closed |
| Breaker per instance | Simple | Each instance learns separately, a few extra failures |

## Retry vs breaker (recap)
Retry handles the short blip. Breaker handles the long outage. Need both.

## Interview one-liner
> "A circuit breaker tracks the failure ratio over a sliding window. Past a threshold it opens and fails fast instead of calling the sick dependency, then goes half-open after a break duration and sends a probe. It protects my threads and the dependency, and I pair it with a fallback."

## Quick check
Why MinimumThroughput? (So a tiny sample like 1 failure out of 2 calls does not trip the breaker.)

Next: **#7 Bulkhead isolation**.
