# 35. HTTP Resilience: Bulkhead Isolation

## Problem
Order API calls Payment and Recommendations. Recommendations becomes slow, every call holds a thread for 10 s.

```text
Order API: 100 threads shared by everything
Recommendations slow -> 100 threads stuck waiting on it
Payment is healthy, but no free thread to call it -> checkout fails
```

A non-critical dependency took down the critical one. Timeouts and breakers help, but until they trigger the shared pool is exposed.

## What
Named after ship compartments: a leak in one compartment does not sink the ship.

Give each dependency **its own limited share of resources**, so a failing dependency can only use up its own share.

```text
Order API (100 threads)
  Payment          -> max 40 concurrent calls
  Inventory        -> max 30
  Recommendations  -> max 10
  everything else  -> the rest
```

Recommendations slow and its 10 slots full: further calls to it are **rejected immediately**. Payment still has its own 40 slots.

## How to build it

| Way | Idea |
| --- | --- |
| Concurrency limit per dependency | Max N in-flight calls, extra calls wait briefly or are rejected |
| Separate HttpClient / handler per dependency | Own connection pool (`MaxConnectionsPerServer`) |
| Separate queues / workers | Background jobs: one queue and consumer pool per job type |
| Separate deployments / pods | Strongest isolation: critical traffic on its own instances |

## C# (Polly v8)

```csharp
builder.Services.AddHttpClient<IRecommendationClient, RecommendationClient>()
.AddResilienceHandler("reco", b =>
{
    b.AddConcurrencyLimiter(permitLimit: 10, queueLimit: 5); // bulkhead
    b.AddTimeout(TimeSpan.FromSeconds(1));
});
// When full: RateLimiterRejectedException -> return fallback (empty list)
```

## Sizing example (Little's Law)
Concurrent calls = request rate x latency.
- Recommendations: 50 req/s x 0.1 s = about 5 concurrent in normal times.
- Set the limit at about 2x = **10**.
- If it becomes slow (2 s): 10 slots fill, the rest are rejected. That is the protection.

## Bulkhead vs circuit breaker

| | Bulkhead | Circuit breaker |
| --- | --- | --- |
| Question | How much can this dependency consume? | Is this dependency healthy? |
| Reacts to | Concurrency (always on) | Failure ratio (after failures) |
| Protects | Your other features | Your threads and the dependency |

Complementary: bulkhead contains damage immediately, breaker stops calls after enough failures.

## Industry
Netflix Hystrix: thread-pool isolation per dependency. Resilience4j: Bulkhead module. Envoy / Istio: connection and request limits. Kubernetes: separate pods and resource quotas per workload.

## Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Small limits | Strong isolation | Rejects calls on legitimate spikes |
| Large limits | Fewer rejections | Weak protection |
| Queue allowed | Absorbs short bursts | Adds latency, can hide overload |
| Many bulkheads | Fine-grained safety | More config to tune and monitor |
| Reserved capacity | Critical path always has room | Idle capacity |

Always pair with a **fallback**: rejected calls need something to return.

## Interview one-liner
> "A bulkhead gives each dependency its own limited share of resources, like a concurrency limit or its own connection pool, so a slow non-critical dependency cannot starve the critical path. I size it from rate x latency, pair it with a fallback for rejected calls, and use it with a circuit breaker."

## Quick check
Payment 100 req/s, latency 200 ms. Roughly what concurrency limit? (100 x 0.2 = 20 normal, so about 40.)

Next: **#8 Fallback**.
