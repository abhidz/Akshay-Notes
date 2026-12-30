# 42. HTTP Resilience: Interview Angle

How to read this: start with the story and the 60-second answer. Then use the question cards as practice. The numbers are from your own POC (`ResiliencePoc`), so you can say "I built it and measured it".

## 1. The story that opens most answers

> "Payment got slow. Order API had a 100-thread pool, every call waited 10 s, and in two seconds all threads were stuck. Order API was down, even though only Payment was slow. One slow service took down the one that called it."

That is a **cascading failure**. Everything in this topic exists to stop it. If you remember only one sentence: **failures are normal, so make sure a slow or dead dependency can only hurt itself.**

## 2. The 60-second answer ("Make Order call Payment resiliently")

Say these in order, one short sentence each:

1. **Timeout** on every call: connect 1 s, per attempt 2 s (just above Payment's p99), and a total cap so a user never waits more than about 7 s.
2. **Retry** only transient failures (timeout, 503, 429, connection errors), 2 retries, **exponential backoff with jitter**, honor `Retry-After`. Never retry 400, 401, 404.
3. **Idempotency key** (the order id) so a retried POST can not charge twice.
4. **Circuit breaker**: if half the recent calls fail, stop calling for 15 s, then send one test call.
5. **Bulkhead**: at most N orders waiting on Payment, the rest rejected fast.
6. **Fallback**: none for payment (never fake a success), a default list for non-critical things like recommendations.
7. **Monitor** retries, breaker state, timeouts, rejections and fallbacks, because these patterns hide failures.

Then add one trade-off to sound senior: "Every layer adds latency and config, so I tune numbers from p99 and measure."

## 3. Question cards

### "Service B is slow. What happens to A?"
Without protection: A's threads and connections wait, pile up, A stops serving everything, and A's callers are hit next (cascade). With protection: the timeout frees resources after 2 s, the bulkhead caps how many wait, the breaker stops calling, the fallback answers with something simple.
**Your POC:** Payment `slow` made one order take 10 s. With a 2 s timeout and 3 attempts it fails in about 6.6 s. With 8 parallel orders and a limit of 3, 5 were rejected in about 50 ms.

### "How do you choose timeout and retry values?"
Not by guessing: from the dependency's **p99** (attempt timeout about 2x p99), from your own time budget, and timeouts that **shrink as you go deeper** (gateway 10 s, order 8 s, payment 7 s total, 2 s per attempt). Total = attempts x timeout + backoff, and it must be less than what the caller waits.
**Trap:** a caller that gives up after 5 s while you still retry for 9 s wastes the work.

### "What is a retry storm?"
A dependency slows down, every caller retries, load multiplies (3 retries = 4x), and the dependency can never recover.
**Fixes:** backoff **and jitter** (jitter spreads callers, backoff alone still retries in waves), 2 to 3 attempts, retry at **one layer** only, a breaker, and optionally a retry budget (retries at most 10% of traffic).
**Your POC:** in `503` mode one order made 3 calls to Payment, a 3x amplification factor.

### "Why jitter if you already have exponential backoff?"
1000 callers fail at the same moment and all wait exactly 200, 400, 800 ms, so the waves still land together. Jitter randomizes each caller's wait so the retries spread out.

### "Is it safe to retry a POST?"
Not by itself. The first attempt may have worked and only the answer was lost.
**Your POC:** `drop` mode saved the payment and cut the connection, retries sent it again, and **one order created 3 payments**. The fix is an **idempotency key**: the client generates one unique id per business operation (here the order id), sends it on every attempt, and the server returns the saved answer instead of charging again. Industry saves the key **before** the work, under a unique index and in the same database transaction as the payment (details in note 33).

### "Retry vs circuit breaker?"
Retry asks "was that one call unlucky?" (milliseconds). The breaker asks "is the dependency really sick, should I stop calling for a while?" (seconds to minutes). You need both: retry for blips, breaker for outages.
**Your POC:** the breaker opened after the 5th failure, orders then failed in about 20 ms, and Payment received 5 calls instead of an endless stream.

### "Explain the breaker states."
Closed (normal), Open (calls fail instantly, nothing sent), Half-open (after the break time, one test call: success closes it, failure opens it again). Trip rule: failure ratio over a window, with a **minimum number of calls** so 1 failure out of 2 does not trip it.
**Trade-off you can mention:** in the POC orders 5 and 6 failed even though Payment had already recovered, because the breaker was still waiting out its 15 s.

### "Bulkhead vs rate limiter vs load shedding?"
- Bulkhead: caps how many of **my calls** can be in flight to one dependency.
- Rate limiter: limits how much **one client** may send to me (429 plus `Retry-After`).
- Load shedding: when **the whole server** is overloaded, drop low-priority requests on purpose (503).
Rejecting fast is better than serving everyone slowly: 1000 happy users instead of 1500 timeouts.

### "When should you NOT use a fallback?"
For critical actions. A fake "payment successful" is dangerous. Payment fails clearly. Fallbacks are for non-critical things: a default or cached list for recommendations. And always **log and alert on fallbacks**, because they hide outages.
**Your POC:** with Recommendations down the page still answered 200 with a default list, and the log said `fallback used`.

### "How do you know it is working?"
Resilience hides failures, so monitor it: retry rate and amplification, breaker state and flapping, timeouts and attempt latency vs p99, rejections, fallback rate. Alert on the user-facing SLO, and use the rest to explain why. Metrics say how many, logs say which and why (our log lines carry a `Reason`).

### "Where do you put it: in the app or in the mesh/gateway?"
Both exist. A service mesh (Envoy, Istio) gives uniform timeouts, retries and breaker without code changes. In the app you can use business knowledge: idempotency keys, what a fallback should return, which errors are safe to retry. Do not stack the same retry in both, or you multiply.

### "Timeout vs the user closing the browser?"
Pass the `CancellationToken` all the way down, so abandoned work stops (in the POC, Payment stopped waiting when Order gave up).

## 4. Traps interviewers listen for

| Trap | Why it hurts |
| --- | --- |
| Retry at every layer | Gateway x Order x Payment, 4 attempts each = **64 calls** at the bottom for one user request |
| No timeout | Default HttpClient timeout is 100 s, threads pile up |
| Retrying 4xx | A 400 will fail the same way every time |
| Retry without idempotency | Duplicate charges |
| Backoff without jitter | Callers stay in sync |
| Fallback that fakes success | Hides outages, wrong for critical actions |
| One setting for every dependency | Search (50 ms), Payment (800 ms) and exports (20 s) need different numbers |
| Resilience with no monitoring | Silent degradation |

## 5. Your POC numbers (quote them)

| What I did | What I measured |
| --- | --- |
| Slow Payment, 2 s attempt timeout, 3 attempts | Order failed after about 6.6 s |
| Flaky Payment (fails once) | Order succeeded in about 0.2 s, Payment saw 2 calls |
| Payment down (503) | 3 calls per order; the breaker opened after 5 failures; later orders failed in about 20 ms |
| Payment 429 with `Retry-After: 5` | Retry waited the server's 5 s, twice: about 10 s total (so a total timeout is needed) |
| 8 parallel orders, limit 3, slow Payment | 3 accepted, 5 rejected in 30 to 100 ms; Payment got 9 calls instead of 24 |
| `drop` + retry, no idempotency | 1 order, **3 payments** |
| Recommendations down | 200 with a default list, in 0.05 s (503) or 1.2 s (slow, after the 1 s timeout) |

## 6. Cheat sheet

```text
Every call:  timeout (p99-based)  ->  retry transient only (backoff + jitter, 2-3 tries, one layer)
             -> idempotency key for POST  ->  breaker (ratio + minimum calls)  ->  bulkhead (rate x latency x 2)
             -> fallback only if non-critical  ->  monitor all of it, log the reason
Order outside-in:  fallback, bulkhead, total timeout, retry, breaker, attempt timeout
Status codes:      retry 408, 429 (Retry-After), 5xx, timeouts.   Never retry 400, 401, 403, 404, 409, 422.
```

## 7. Follow-up questions to expect

- "What if the breaker opens in every instance at the same time?" Each instance sends only one test call, and you can add jitter to the break duration.
- "What if the retry succeeded but the user also clicked twice?" Idempotency key per operation, plus a unique business key.
- "How would you test it?" Fault injection (note 41).
- "What would you do differently at scale?" Mesh-level policies, adaptive concurrency limits, retry budgets, dashboards and alerts per dependency.

## Quick check

Order retries Payment 3 times, and Gateway retries Order 3 times. Payment is down. How many calls hit Payment for one user request? (Each layer makes 1 + 3 = 4 attempts, so 4 x 4 = 16.)

This was the last topic of HTTP Resilience. Next: Messaging hardening (outbox, inbox, DLQ).
