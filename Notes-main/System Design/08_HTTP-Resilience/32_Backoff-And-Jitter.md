# 32. HTTP Resilience: Backoff and Jitter

## Problem
Retry immediately, many times, from many callers:

```
Payment hiccups at t=0. 1000 Order instances/requests fail at the same moment.
t=0     1000 calls   -> fail
t=0.2s  1000 retries -> hit a service that is still recovering -> fail
t=0.4s  1000 retries -> fail again
```

Everyone retries **together**, so Payment gets a wave of traffic again and again (**thundering herd**). It never gets room to recover.

## What
- **Backoff:** wait longer between each retry, so a struggling service gets breathing room.
- **Jitter:** add **randomness** to the wait, so callers do not all retry at the same instant.

## Backoff types

| Type | Waits (base 200 ms) | Note |
| --- | --- | --- |
| Fixed / constant | 200, 200, 200 | Simple, but still a steady hammer |
| Linear | 200, 400, 600 | Slightly better |
| **Exponential** | 200, 400, 800, 1600 | Industry default: backs off fast |

Always put a **cap** (e.g. max 5-30 s) and a **max attempts**, otherwise exponential grows without limit.

## Why jitter is needed even with exponential backoff
1000 callers all fail at t=0, all use 200, 400, 800 ms exactly. Retry waves still hit at 0.2 s, 0.6 s, 1.4 s, all 1000 together. Backoff only spreads waves **in time**, not **across callers**.

With jitter (random wait in a range), the 1000 retries spread over the whole window:

```
Without jitter: |||||||||||| (1000 at 0.2s)        |||||||||||| (1000 at 0.6s)
With jitter:    |  | || |  | |||| | |  | || |  |   (spread between 0 and 0.2s, then 0 and 0.6s ...)
```

### Jitter strategies (AWS Architecture Blog)
- **Full jitter:** `sleep = random(0, base * 2^attempt)` (simple, very good spread)
- **Equal jitter:** `sleep = half + random(0, half)`
- **Decorrelated jitter:** `sleep = random(base, previous_sleep * 3)` (best spread, what Polly v8 `UseJitter` is based on)

Example (base 200 ms, attempt 2): no jitter = 800 ms. Full jitter = any value 0-800 ms, e.g. 310 ms for one caller, 720 ms for another.

## Respect `Retry-After`
If the server sends `429` or `503` with `Retry-After: 5`, wait at least 5 s. The server knows its recovery time better than your formula.

### What `ShouldRetryAfterHeader = true` really does
It **overrides the delay only when the header is present** (default is false = header ignored).

| Response | Wait before the retry |
| --- | --- |
| Has `Retry-After: 5` | 5 s. `Delay`, `BackoffType`, `UseJitter` skipped for this retry |
| No header (typical 500, 502, timeout) | Normal formula: exponential backoff + jitter |

Still applies: `MaxRetryAttempts`, per-attempt and total timeouts (server says 120 s but total timeout is 7 s = call fails on timeout, do not wait 120 s in a user request).
Caveats: no jitter on the server's value (same "5 s" for everyone = herd, good servers vary it). Do not trust blindly (cap it; if longer than remaining budget, fail fast or use fallback).
User-facing call: give up or fallback if `Retry-After` is too long. Background job: honor it fully.

### Who sends `Retry-After` (it is NOT on every failure)

| Response | Has `Retry-After`? |
| --- | --- |
| Timeout / connection reset | Never (no response at all) |
| 400, 401, 403, 404 and other permanent 4xx | No, and not needed (we do not retry these) |
| **429 Too Many Requests** | Yes, when the server has a rate limiter: the server knows when your window resets, so it binds the header |
| **503 Service Unavailable** | Only if we implement it ourselves (overload, planned maintenance) |
| 500 and other 5xx | Almost never. Add it ourselves only if we really know the recovery time |

Summary:
- Server **with a rate limiter**: set `Retry-After` on the **429** response (we implement it in `OnRejected`).
- **4xx**: not needed (429 is the only 4xx where it makes sense, 408 optionally).
- **5xx**: server must add it on its own, usually only for 503 (overload / maintenance). Otherwise caller uses its own backoff + jitter.
- Public APIs that send it: GitHub, Stripe, OpenAI, Azure services, API gateways (APIM, AWS API Gateway). Internal services usually do not, unless the team adds it.
- ASP.NET Core rate limiter does not add it by default:

```csharp
options.OnRejected = (ctx, ct) =>
{
    if (ctx.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        ctx.HttpContext.Response.Headers.RetryAfter = ((int)retryAfter.TotalSeconds).ToString();
    ctx.HttpContext.Response.StatusCode = 429;
    return ValueTask.FromResult(0);
};
```

- Check any API yourself: `curl -i` until it returns 429, look at response headers.
- `ShouldRetryAfterHeader = true` is safe to leave on: if the header is missing it falls back to our backoff.

## Trade-offs
| Choice | Benefit | Cost |
| --- | --- | --- |
| Longer backoff | Service recovers, no storm | User waits longer |
| Shorter backoff | Faster success on a real blip | Storm risk |
| Jitter | Spreads load | Less predictable latency (fine) |
| More attempts | Higher success | More total latency and load |

User-facing sync calls: short backoff (100-500 ms), 2-3 attempts. Background jobs: longer backoff (seconds to minutes), more attempts.

## C# (Polly v8)

```csharp
b.AddRetry(new HttpRetryStrategyOptions
{
    MaxRetryAttempts = 3,
    Delay = TimeSpan.FromMilliseconds(200),
    BackoffType = DelayBackoffType.Exponential,
    UseJitter = true,                         // always on in production
    MaxDelay = TimeSpan.FromSeconds(5),       // cap
    ShouldRetryAfterHeader = true             // honor Retry-After
});
```

## Interview one-liner
> "Retries use exponential backoff with jitter and a cap. Backoff gives the dependency room to recover, jitter stops all callers retrying in sync (thundering herd), and I honor Retry-After."

## Quick check
1000 callers, exponential backoff but no jitter. Why is it still a problem? (All callers retry at exactly the same times, so waves still hit together.)

Next: **#5 Idempotency and safe retries**.
