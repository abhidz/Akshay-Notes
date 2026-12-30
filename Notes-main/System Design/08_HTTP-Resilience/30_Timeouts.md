# 30. HTTP Resilience: Timeouts

## Problem
`HttpClient` default timeout is **100 seconds**. If Payment hangs, each Order API thread/request waits up to 100 s. At 100 req/s you have about 10,000 requests stuck in 100 s. Memory, connections and threads run out, so Order API dies too (cascading failure).

## What
A timeout is the maximum time you wait for a call. After that you give up and free the resources. It is the **first and most important** resilience rule: every outbound call must have one.

## Why
- A slow dependency is worse than a dead one. A dead one fails fast (connection refused). A slow one holds your resources.
- Fast failure lets retry, breaker and fallback do their job. Without a timeout none of them ever triggers.

## Types of timeout

| Type | Meaning | Typical value |
| --- | --- | --- |
| Connect timeout | Time to open the TCP connection | 1-3 s |
| Per-attempt (request) timeout | One try, end to end | based on p99 of the dependency |
| Total timeout | Whole operation including all retries | less than the caller's own timeout |

## How to choose the value
Use the dependency's latency, not a guess.

Example: Payment p50 = 100 ms, p99 = 800 ms.
- Per-attempt timeout = about 1.5-2 s (a bit above p99).
- 3 attempts x 2 s = 6 s worst case. So total timeout = about 7 s.
- The user-facing API timeout must be larger than the total (say 10 s), never smaller.

**Rule:** timeouts shrink as you go deeper. Gateway 10 s > Order 7 s > Payment 2 s. Otherwise the caller gives up while the callee is still working (wasted work).

## C# example

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(c =>
{
    c.BaseAddress = new Uri("https://payment");
    c.Timeout = TimeSpan.FromSeconds(10);   // outer safety net (default is 100 s)
})
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
{
    ConnectTimeout = TimeSpan.FromSeconds(2) // connect timeout
})
.AddResilienceHandler("pay", b =>
{
    b.AddTimeout(TimeSpan.FromSeconds(2));   // per-attempt timeout (Polly v8)
});
```

Also pass the incoming `CancellationToken` so that if the user disconnects, the outbound call is cancelled:

```csharp
await _client.GetAsync(url, cancellationToken);
```

## Trade-offs

| Too short | Too long |
| --- | --- |
| Healthy slow calls fail (false failures), more retries, more load | Threads/connections pile up, cascade |

Tune with real p99 numbers from metrics, not guesses.

## How to calculate a timeout (real-life method)

### Step 0: what are p50 / p95 / p99
Sort all response times of 1000 calls, fastest to slowest.
- p50 (median) = the 500th call. Half the users are faster. "Typical" call.
- p95 = the 950th call. 5% of calls are slower than this.
- p99 = the 990th call. 1% of calls (10 of 1000) are slower than this.
- Average is misleading: a few 10 s calls hide inside a nice-looking average. Always use percentiles.

### Step 1: get the numbers (never guess)
Look at the dependency's latency **as seen from your service** (includes network + queueing), for at least 1-2 weeks, covering peak hours.

Application Insights (KQL):
```kusto
dependencies
| where timestamp > ago(14d) and target has "payment"
| summarize p50=percentile(duration,50), p95=percentile(duration,95),
            p99=percentile(duration,99), p999=percentile(duration,99.9)
  by bin(timestamp, 1h)
| order by p99 desc
```
Prometheus: `histogram_quantile(0.99, sum(rate(http_client_request_duration_seconds_bucket{target="payment"}[5m])) by (le))`

Take the **worst busy hour**, not the quiet night average.

### Step 2: worked example (Payment, from the dashboard)

| Metric | Value |
| --- | --- |
| p50 | 120 ms |
| p95 | 400 ms |
| p99 | 900 ms |
| p99.9 | 3 s |
| Payment team SLO | p99 < 1 s |

Our own budget: user-facing checkout promises a response within **8 s** (gateway timeout 10 s).

**A. Per-attempt timeout** = about 2 x p99 = 1.8 s, round to **2 s**.
- Covers 99% of calls plus a safety margin.
- Slower than 2 s means "probably stuck", so cancel and retry is better than waiting for the 3 s tail.

**B. Connect timeout** = **1 s** (a healthy connect takes a few ms, so slow connect = bad node, fail fast).

**C. Retries** = 2 retries (3 attempts), backoff 200 ms then 400 ms.

**D. Total timeout** = 3 attempts x 2 s + backoff 0.6 s = 6.6 s, round to **7 s**.

**E. Check against the budget (top-down):**
```
Gateway      10 s   (outermost)
Order API     8 s   (user budget)
Payment total 7 s   <- must be < 8 s, OK
Payment try   2 s
```
If D came out larger than the budget, reduce attempts or the per-attempt timeout. Never exceed the budget.

**F. Sanity check on failure rate:** about 1% of calls are over 900 ms, only about 0.1% are over 3 s, so a 2 s timeout cuts off roughly 0.5% of calls. Each retry is very likely to be fast, so 3 attempts all failing is tiny. Good.

### Formula cheat sheet
```
per-attempt timeout = 1.5 to 3 x p99      (round up; use SLO if p99 is unknown)
connect timeout     = 1 to 3 s
total timeout       = attempts x per-attempt + sum(backoff)
total timeout       < caller's timeout < caller's caller's timeout
```

### Extra practices
- Different values per dependency (Payment 2 s, Email 5 s, Search 500 ms). Never one global value.
- Different values per operation: a report/export call may legitimately need 30 s, use a separate client for it.
- Third-party APIs: use their documented SLA, and be more generous.
- Pass CancellationToken so the deadline travels downward.
- Review quarterly and after each release of the dependency. Alert on "timeout rate" per dependency.
- If p99 is very close to p50 (stable service), you can go tighter. If p99 is 20x p50 (spiky), investigate the dependency instead of just raising the timeout.

## Interview one-liner
> "Every outbound call has a connect timeout and a per-attempt timeout set just above the dependency's p99, and timeouts shrink as you go deeper so the caller never gives up before the callee. I also propagate CancellationToken."

## Quick check
Gateway timeout is 5 s, Order retries Payment 3 times with 3 s each. What is wrong? (Total 9 s > 5 s: gateway has already given up, Order keeps working for nobody.)

Next: **#3 Retry**.
