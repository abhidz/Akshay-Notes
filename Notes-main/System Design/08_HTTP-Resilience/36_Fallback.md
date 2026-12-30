# 36. HTTP Resilience: Fallback

## Bulkhead ship idea (simple English)
A ship has walls inside. If one room gets water, the walls keep the water in that room. The ship does not sink. In our app, a limit keeps a failing service's problem in its own "room", so other parts keep working.

## Problem
Recommendation service is down. Bulkhead rejects the call, or the breaker is open. The product page needs something to show. Without a fallback the whole page fails with an error, even though only a small feature is broken.

## What
A fallback is a **Plan B**. If the call fails, return a simple, safe answer instead of an error.

## Types of fallback

| Type | Example |
| --- | --- |
| Empty or default value | Recommendations down, show an empty list. Page still loads |
| Cached (old) data | Show last good recommendations from 10 minutes ago |
| Simple alternative | Show "top 10 popular items" instead of personal suggestions |
| Another service | Backup payment provider, or second region |
| Do it later | Email service down, put the email in a queue, send later |
| Friendly error | "Please try again in a few minutes" instead of a crash |

## When NOT to use a fallback
Never fake success for **important actions**.
- Payment fails: do NOT return "payment successful". Show a clear error or ask to retry.
- Stock check fails: do not assume "in stock" if overselling is expensive.

Rule: fallback for nice-to-have features is fine. For critical features, fail clearly, or use a safe backup.

## C#

```csharp
public async Task<List<Product>> GetRecommendationsAsync(int userId, CancellationToken ct)
{
    try
    {
        return await _client.GetFromJsonAsync<List<Product>>($"/reco/{userId}", ct)
               ?? new();
    }
    catch (Exception ex) when (ex is HttpRequestException
                                  or BrokenCircuitException
                                  or RateLimiterRejectedException
                                  or TimeoutRejectedException)
    {
        _logger.LogWarning(ex, "Recommendations failed, using fallback");
        return await _cache.GetPopularProductsAsync();   // Plan B (or return new())
    }
}
```

Polly v8 also has `AddFallback(...)` in the pipeline, but a simple try/catch in code is often clearer.

## Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Empty default | Simple, page always loads | Users silently lose the feature |
| Cached old data | Looks normal | Data can be stale or wrong |
| Backup service | Full function stays | Extra cost and complexity |
| Hiding failures | Smooth user experience | Team may not notice the problem |

Biggest danger: a fallback that **hides** a real outage. Always log and count fallbacks, alert when the count rises.

## Industry
- Netflix: if personalized rows fail, show a generic popular list, never a blank screen.
- Amazon: product page loads even if reviews or recommendations are down. This is **graceful degradation**.

## Interview one-liner
> "For non-critical dependencies I add a fallback, such as a cached or default response, so the user still gets a working page. For critical operations like payment I do not fake success, I fail clearly. I always log and alert on fallbacks so they do not hide outages."

## Quick check
Which of these should NOT get a "fake success" fallback: recommendations, payment, recently viewed? (Payment.)

Next: **#9 Rate limiter, load shedding, 429 and Retry-After**.
