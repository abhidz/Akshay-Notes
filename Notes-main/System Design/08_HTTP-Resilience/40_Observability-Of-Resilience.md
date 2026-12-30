# 40. HTTP Resilience: Observability (what to monitor and why)

Related: [34_Circuit-Breaker.md](34_Circuit-Breaker.md), [35_Bulkhead-Isolation.md](35_Bulkhead-Isolation.md), [36_Fallback.md](36_Fallback.md), [39_DotNet-Implementation-POC.md](39_DotNet-Implementation-POC.md), and the SLO note `Observability/26_SLO-SLI-And-Alerting.md`.

## Problem: resilience hides failures

Every resilience pattern is designed to **hide** a failure from the user:

| Pattern | What it hides |
| --- | --- |
| Retry | A failed call that worked the second time |
| Fallback | A dead dependency (user still gets a default answer) |
| Circuit breaker | A whole outage (calls fail fast instead of hanging) |
| Bulkhead | A slow dependency (extra calls rejected quickly) |

If nobody watches, the system can run for days with 50% of calls retried, or with a dependency down and a fallback silently answering, and the first alert is a total outage. **Resilience without monitoring is silent degradation.** The user sees "fine", and you see nothing.

## What to monitor (the table to remember)

| # | Signal | What to measure | What it tells you | Why it matters |
| --- | --- | --- | --- | --- |
| 1 | **Retry count / rate** | Retries per second, % of calls that needed a retry, how many succeeded on retry | The dependency is getting sick **before** users see errors | Early warning. Also shows load amplification: 3 attempts = 3x traffic on a sick service |
| 2 | **Circuit breaker state** | State (closed, open, half-open), number of state changes, time spent open | Open = the dependency is effectively down for this caller | Open for minutes = real outage. Many open/close changes = flapping (bad thresholds or unstable dependency) |
| 3 | **Timeouts** | Timeout count/rate, latency of each attempt (p50, p95, p99) next to the timeout value | Dependency is slow, or the timeout is too tight or too loose | The input for tuning timeouts (set them from p99, see note 30) |
| 4 | **Rejections** | Bulkhead rejections, calls skipped by an open breaker, 429s received from the dependency | Our own protections are firing: calls were never made or were refused | Bulkhead limit too low, or the dependency is slow, or we are being rate limited |
| 5 | **Fallback usage** | How many calls were answered by a fallback, and why | Users are getting degraded answers | A fallback hides an outage: alert if the rate stays high |
| 6 | **User-facing result** | Success rate and latency (p50, p95, p99) of the operation the user called, **including all retries** | What the user really experiences | This is the SLI. It is what you alert on |
| 7 | **Saturation** | In-flight calls versus the bulkhead limit | How close we are to rejecting | Rising to the limit = rejections are coming |

## Why each one (with real numbers from our POC)

- **Retries:** in `503` mode every order made **3 calls** to Payment, which is a **3x amplification factor** (calls to Payment divided by orders). In `drop` mode one order created **3 payments**. A graph of "calls to dependency / user requests" shows a retry storm immediately.
- **Breaker:** after the 5th failure it opened, orders then failed in about 20 ms and Payment received no traffic. You want to **know it opened**, when, and for how long. Orders 5 and 6 failed even though Payment had recovered: the metric "time spent open" makes that visible.
- **Timeouts:** with a 2 s attempt timeout and `slow` Payment, one order took about 6.6 s (3 attempts). Only a latency histogram tells you whether 2 s is right (compare with p99).
- **Rejections:** 8 parallel orders with a limit of 3 gave 5 rejected in about 50 ms. A non-zero rejection rate means either the limit is wrong or the dependency is slow.
- **Fallback:** the Recommendations fallback returned a 200 for every failure. Without the `Recommendations fallback used` log line nobody would know it was down.

## Logs: what to write (what we did in the POC)

Metrics tell you **how many**. Logs tell you **which one and why**. In the POC every failure is logged with a reason:

```text
Order ... failed after 774 ms. Reason: PaymentError. ...503 (Service Unavailable)
Order ... failed after 0 ms.   Reason: CircuitOpen. Circuit breaker is open ...
Order ... failed after 2 ms.   Reason: BulkheadFull. Bulkhead is full ...
Recommendations fallback used. Reason: TimeoutRejectedException
```

Good practice for resilience logs: attempt number, delay before the retry, the reason, which dependency, and a correlation id so one request can be followed across services (see `Observability/8_CorrelationId.md`). Log **every fallback** and **every breaker state change**.

## What Polly publishes (checked in the POC)

Polly v8 (and `Microsoft.Extensions.Http.Resilience`) publish a .NET `Meter` named **`Polly`** with three instruments. I confirmed these names with a small probe:

| Instrument | Type | Use |
| --- | --- | --- |
| `resilience.polly.strategy.events` | Counter | Counts events such as retries, breaker opened or closed, timeouts, fallbacks (event names come from the Polly docs, not verified in the POC) |
| `resilience.polly.strategy.attempt.duration` | Histogram (milliseconds) | Duration of each attempt (tags: pipeline name, strategy, exception type, attempt number, handled or not) |
| `resilience.polly.pipeline.duration` | Histogram (milliseconds) | Duration of the whole operation including retries |

Notes from the probe: the metrics only flowed after `AddMetrics()` was registered (ASP.NET Core registers it by default), and in my test the `strategy.events` counter did not show up while the two histograms did, so verify the counter before relying on it.

## What we did and did not do in the POC

| Item | Status |
| --- | --- |
| Log line with `Reason` for every failed order, `OnFallback` log for recommendations | Done |
| `GET /metrics` on the Order API with `prometheus-net` (runtime numbers: CPU, memory, GC) | Done, harmless |
| Publish **Polly's** metrics through `prometheus-net` | **Tried, did not work.** With a filter on the `Polly` meter the adapter connected exactly 3 instruments, but `/metrics` showed 0 Polly lines. Same result in an isolated probe, with and without histogram buckets. Cause not found. |
| Prometheus scrape job, Grafana dashboard | Not built |

The standard way that should work (not built): OpenTelemetry metrics, `AddOpenTelemetry().WithMetrics(m => m.AddMeter("Polly").AddPrometheusExporter())` plus `app.MapPrometheusScrapingEndpoint()`. EC.Api already uses OpenTelemetry for traces, so it would be consistent. The Prometheus exporter package is still a pre-release version.

### How it would plug into the EC stack
- Prometheus (in `CoreApplication/docker-compose.yml`) scrapes `ec-api` (3 replicas through DNS service discovery) and `ec-notification` (port 9101). A new service needs **one new scrape job** in `prometheus/prometheus.yml`.
- Grafana has Prometheus, Loki and Tempo datasources, but **no dashboards**. A dashboard JSON file would go into `grafana/provisioning/dashboards/`.
- EC.Api makes no outbound HTTP calls (it uses RabbitMQ and SQL Server), so it has nothing resilience-related to measure today. That is why the POC uses the Order API.

## Dashboard (what the panels would be)

| Panel | Query idea (names depend on the exporter) |
| --- | --- |
| Retries per second, per dependency | rate of the events counter where event = retry |
| Amplification factor | calls to the dependency / calls from users |
| Breaker state | gauge or event: closed = 0, half-open = 1, open = 2, plus a state-change counter |
| Attempt latency p50, p95, p99 vs the timeout line | histogram quantiles of attempt duration |
| Timeouts per minute | events where event = timeout |
| Bulkhead rejections and in-flight vs limit | rejection counter, in-flight gauge |
| Fallbacks per minute | events where event = fallback |
| User-facing success rate and p99 | the SLI |

## Alerts: alert on symptoms, use the rest for diagnosis

Following note 26 ("alert on symptoms, not causes"): the **page** goes on the user-facing SLO (success rate, latency). The resilience signals explain **why**, and a few of them also deserve their own alert because they hide problems:

| Alert (examples, thresholds are illustrative) | Meaning |
| --- | --- |
| Success rate of the user operation below the SLO | Users are hurt: page |
| Breaker open for more than 2 minutes | A dependency is really down for us |
| Breaker changed state more than N times in 10 minutes | Flapping: bad thresholds or unstable dependency |
| Retry ratio above 10% for 5 minutes | Dependency is sick, a retry storm is possible |
| Fallback rate above 5% for 5 minutes | Degraded answers are being served |
| Bulkhead rejections greater than 0 for 5 minutes | Limit too low or dependency slow |
| Attempt p99 close to the timeout | Timeout too tight, or the dependency is slowing down |

Rule: a retry or a fallback is **not** an error for the user, but a **rising rate** of them is the early warning.

## Interview one-liner

> "Resilience patterns hide failures, so I monitor them. I watch retry rate and the amplification factor, circuit breaker state and flapping, timeouts and attempt latency against p99, rejections from bulkheads and rate limits, and fallback usage. I alert on the user-facing SLO, and use these signals to explain why and to catch silent degradation early. Metrics tell me how many, logs tell me which and why, traces show the path."

## Quick check

Orders succeed 100% of the time, but 40% of calls to Payment are retried. Is everything fine? (No. Payment is sick, and the retries hide it and add load. Watch the retry rate.)

Next: **#13 Testing resilience** or **#14 Interview angle**.
