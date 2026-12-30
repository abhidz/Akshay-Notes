# 29. HTTP Resilience: Intro (What, Why, Problem, Trade-offs)

## 1. Problem statement

In microservices, one user request fans out into many HTTP calls.

```
User -> Order API -> Payment API -> Bank gateway
                  -> Inventory API
                  -> Email API
```

Every arrow can be slow, can fail, or can fail halfway. In a network you cannot tell "slow" from "dead".

**Example (the classic outage):**
- Payment API becomes slow (10 s instead of 100 ms).
- Order API has 100 threads. Each order call waits 10 s on Payment.
- In 2 seconds all 100 threads are stuck waiting.
- Order API now cannot serve even `GET /health` or product browsing. **Order API is down because Payment is slow.**
- Services that call Order API now hang too. This is a **cascading failure**.

## 2. What is HTTP resilience

Making a service **survive, and recover from, failures of the services it calls**, without taking the whole system down.

Toolbox (each gets its own note):

| Tool | One-line job |
| --- | --- |
| Timeout | Never wait forever |
| Retry (+ backoff, jitter) | Survive short glitches |
| Idempotency | Make retries safe |
| Circuit breaker | Stop calling a dead service |
| Bulkhead | One bad dependency cannot eat all resources |
| Fallback | Give a degraded answer instead of an error |
| Rate limiter / load shedding | Protect yourself and the dependency |

## 3. Why / purpose

- Failures are **normal**, not exceptional. 99.9% per dependency x 5 dependencies = about 99.5% overall (about 3.6 h down per month).
- Goal is **graceful degradation**: checkout still works even if recommendations are down.
- Protect **your** service, protect the **struggling dependency** (no retry storm), protect the **user** (fast error beats a 60 s spinner).

## 4. Transient vs permanent failures

| Type | Examples | Right response |
| --- | --- | --- |
| Transient | timeout, 503, 429, connection reset, brief deploy | Retry with backoff |
| Permanent | 400, 401, 403, 404, validation error | Do NOT retry, fix the request |
| Sustained outage | dependency down for minutes | Circuit breaker + fallback |

## 5. Industry level (how top companies think)

- **Netflix:** Hystrix (circuit breaker + bulkhead) made "fallback to a cached or default list" standard. Chaos Monkey tests it in production.
- **Amazon:** timeouts + retries with jitter on every call, plus "retry budgets". Their well-known guidance: retries must be capped or they amplify outages.
- **Google:** SRE book covers load shedding and "cascading failures".
- **Service mesh (Istio / Envoy / Linkerd):** timeouts, retries, circuit breaking done in the platform, not in each app.
- **.NET:** `Microsoft.Extensions.Http.Resilience` (Polly v8) with `AddStandardResilienceHandler()`.

Mature teams: every outbound call has a **timeout, a bounded retry, a breaker, and a metric**. No exceptions.

## 6. Trade-offs

| Choice | Benefit | Cost / risk |
| --- | --- | --- |
| Retries | Hide short glitches | Retry storm (3 retries = up to 4x load on a sick service); duplicates if not idempotent; higher latency |
| Short timeout | Fast failure, frees threads | False failures on legitimately slow calls |
| Long timeout | Fewer false failures | Threads pile up, cascade |
| Circuit breaker | Fast fail, gives dependency time to recover | Can reject good calls (false open); needs tuning |
| Fallback | User still gets something | Stale / wrong data; hides real problem if not monitored |
| Bulkhead | Blast radius contained | Lower overall utilization, more config |
| All of the above | Resilient | Complexity, harder debugging, **must be observable and tested** |

**Rule of thumb:** resilience is not "retry everything". Wrong retries make outages worse.

## 7. Interview one-liner

> "Every outbound call needs a timeout. Retries only for transient and idempotent calls, with exponential backoff and jitter. A circuit breaker stops hammering a dead dependency, a bulkhead limits blast radius, and a fallback degrades gracefully. I monitor all of it, because blind retries can turn a small failure into an outage."

## Common doubt: "retry without a breaker is fine, because retries can't fix a down service"

True, retries can't fix it. The problem is **load**, not success.

| | Calls hitting Payment per second (100 users/s) |
| --- | --- |
| No retry | 100 |
| Retry 3x, no breaker | 400 (4x), while Payment is trying to restart |

Over a 5 minute outage: retries only = 100 x 4 x 300 s = 120,000 calls. With a breaker that opens after 10 failures = about 10 calls plus 1 probe every 30 s.

How does the breaker learn the service is up? **Half-open state:** after the wait (say 30 s) it lets ONE test call through. Success = close. Failure = open again.

```
CLOSED --(many failures)--> OPEN --(wait 30s)--> HALF-OPEN
  ^                                                  |
  +-----------(test call succeeds)-------------------+   (fails -> back to OPEN)
```

Retry = handles the short blip. Breaker = handles the long outage. Need both.

## Quick check

Order API retries Payment 3 times on every failure, with no timeout and no breaker. Payment is down. What happens to Order API and to Payment? (Answer: Order threads hang, and Payment gets 4x traffic while it is trying to recover.)

Next: **#2 Timeouts**.
