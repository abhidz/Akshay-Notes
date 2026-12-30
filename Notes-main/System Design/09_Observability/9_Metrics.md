# 9. Metrics (Prometheus)

Status: Implemented and verified end-to-end in Grafana (Oct 2026) — ec-api + ec-notification instrumented, Prometheus scraping, dashboard built manually in Grafana UI.

---

## 1. Real Production Problem

Logs (Serilog → Loki, see [7_Logging.md](7_Logging.md)) answer "what happened on this one request." They do **not** answer:

- "Is `ec-api` currently healthy, right now, in aggregate?" — you'd have to grep thousands of log lines and manually count.
- "What's the p95 latency of `POST /Case` over the last 15 minutes?" — logs give individual durations per request, not a continuously aggregated number.
- "Did error rate spike 5 minutes ago?" — you'd need to repeatedly query Loki and count matches yourself; there's no running counter.
- Alerting ("page someone if error rate > 2% for 5 min") — technically possible on top of Loki, but LogQL counting over raw text is the wrong tool; it wasn't built for high-cardinality numeric aggregation at scale.

At a real company, on-call engineers don't open log search to answer "is the system healthy" — they look at a **metrics dashboard** (request rate, error rate, latency percentiles) that updates every few seconds, with alerts firing automatically off thresholds. That's a different data shape than logs: **numbers over time**, not **text events**.

### p95 latency, in simple words

Sort all request durations fastest → slowest. p95 = the value at the 95th-percentile position — i.e. **"ignore the slowest 5%, what's the worst time for everyone else?"**

Example, 10 requests sorted (ms): `10, 12, 15, 18, 20, 22, 25, 30, 40, 200` → p95 ≈ the 2nd-slowest value (`40` or `200` depending on rounding). With only 10 samples 5% ≈ half a request, so p95 is only meaningful over hundreds/thousands of requests in a time window — never over a handful of samples.

Why not just use **average**? Averages hide pain: 999 requests at 50ms + 1 at 10,000ms → average ≈ 60ms (looks fine), but that one very slow request is real pain for the unlucky user, and the average washes it out. Product companies track p50/p95/p99, rarely plain averages.

---

## 2. Why Existing Design Fails

Trying to get p95/error-rate/request-rate out of **logs** (Loki) instead of a proper metrics system breaks down:

- **Wrong storage shape:** Loki indexes labels, not numeric values, for aggregation math (percentiles, rates). You'd re-parse text and compute percentiles yourself on every dashboard refresh.
- **Cost/volume:** computing a real p95 needs *every* request's duration; re-scanning all logged durations every dashboard refresh is wasteful vs. a system built to pre-aggregate numbers as they happen.
- **No alerting primitive:** "fire if error rate > 2% for 5 minutes" needs a continuously evaluated numeric time series with a comparison operator — what metrics + alerting rules are built for.
- **Different question being asked:** logs answer "what happened on request X" (debugging one incident). Metrics answer "how is the system behaving in aggregate, right now" (health/alerting). Need both, not substitutes.

---

## 3. Architecture

```mermaid
flowchart LR
    API[ec-api /metrics endpoint] -->|scraped every N sec| PROM[Prometheus]
    NS[ec-notification /metrics endpoint] -->|scraped every N sec| PROM
    PROM -->|PromQL| GRAF[Grafana]
    PROM -->|alert rules| ALERT[Alertmanager / notifications]
```

**Push vs pull — the key difference from logging:** logging is **push** (app writes a log line, Alloy ships it, Loki stores it). Metrics here is **pull** — Prometheus reaches out and scrapes an HTTP endpoint (`/metrics`) on the app every N seconds (e.g. 15s). "Scrape" = Prometheus's term for "make an HTTP GET to fetch current metrics," nothing more exotic than polling.

**Why pull instead of push?** Prometheus controls the scrape interval centrally (one config, not per-app), survives app restarts without losing anything mid-flight (just gets the current snapshot next scrape), and an unreachable target is itself a signal ("can't scrape ec-api" = an alert condition) — "is this service even up" for free.

**What's actually exposed at `/metrics`:** not raw per-request text — pre-aggregated counters/histograms your app maintains **in memory** and increments live as requests happen (e.g. `requestCounter++`, duration recorded into a histogram bucket). Prometheus just reads the current totals every scrape:

```
http_requests_total{method="POST",path="/Case",status="200"} 4821
http_request_duration_seconds_bucket{le="0.1"} 4500
```

Think of it as a **live scoreboard the app keeps updating**, and Prometheus just walks up and reads it periodically — no log parsing, no text correlation involved. This pipeline (Prometheus) is entirely separate from the logging pipeline (Loki/Alloy).

### Alternatives to Prometheus

| Option | Notes |
|---|---|
| **Prometheus** | De-facto standard for metrics in cloud-native/Kubernetes world. Open source, free, CNCF project (same foundation as Kubernetes). Pull-based. Our choice. |
| **Datadog** | Very common paid SaaS — push-based agent, metrics+logs+traces in one product, less setup, higher cost. |
| **New Relic / Dynatrace** | Paid APM suites, similar to Datadog — full observability platforms. |
| **CloudWatch Metrics** | AWS-native, auto-collects a lot for free (CPU, memory, ALB request count) without app code, weaker for custom business metrics. |
| **InfluxDB + Telegraf** | Another open-source time-series stack, less dominant than Prometheus for app metrics today. |

Verdict: Prometheus is standard when self-hosting/Kubernetes and wanting open-source + free. Datadog/New Relic are standard at companies paying for a managed all-in-one instead of stitching Prometheus+Loki+Grafana themselves.

### Grafana data sources

Grafana stores nothing itself — purely a query/visualization UI. A **data source** is a configured connection telling Grafana where to fetch data and how to query it; each has its own query language and data shape:

| Data source type | Query language | What it holds |
|---|---|---|
| Loki | LogQL | Logs (text events, labeled) |
| Prometheus | PromQL | Metrics (numeric time series) |
| MySQL/Postgres/SQL Server | SQL | Relational data |
| Elasticsearch | Lucene/DSL | Logs or search-indexed documents |
| Tempo / Jaeger | TraceQL | Distributed traces (future OpenTelemetry topic) |

One Grafana instance, many data sources, each dashboard panel picks which data source + query to use — why the same Grafana is reused across Logging/Metrics/Tracing.

---

## 4. Practical Implementation (plan, not yet done)

1. Add `prometheus-net.AspNetCore` NuGet package to EC.Api (later EC.NotificationService).
2. Register middleware: `app.UseHttpMetrics()` (auto-tracks built-in HTTP metrics — request count, duration histogram, status codes, per route) and `app.MapMetrics()` (exposes `/metrics`).
3. Add a Prometheus container to `docker-compose.yml`, with a `prometheus.yml` config telling it which targets to scrape (`ec-api:8080/metrics`), same idea as Alloy discovering containers for logs.
4. Add Prometheus as a data source in Grafana.
5. Build one panel: request rate, error rate, p95 latency for `ec-api`.
6. (Optional, custom business metric) Add a counter like `cases_created_total`, incremented manually in `CaseCreateCommandHandler` — demonstrates **auto framework metrics** (free, from middleware) vs **custom business metrics** (you define/increment yourself), same "two kinds of lines" distinction as logging's auto request log vs custom app log.

---

## 5. .NET Code Mapping

**ec-api** (`Microsoft.NET.Sdk.Web`, has a Kestrel pipeline) — `prometheus-net.AspNetCore`:

```csharp
var app = builder.Build();

app.UseSerilogRequestLogging();

// Auto-tracks request count/duration/status-code histograms in memory; Prometheus scrapes
// them from /metrics (MapMetrics below). Must run early so every request is measured.
app.UseHttpMetrics();

// ...
app.MapControllers();

// Exposes the current in-memory metrics as plain text for Prometheus to scrape.
app.MapMetrics();
```

**ec-notification** (`Microsoft.Extensions.Hosting` worker, no Kestrel pipeline) — base `prometheus-net` package's standalone `MetricServer`:

```csharp
var app = builder.Build();

// No ASP.NET Core pipeline here, so prometheus-net's own lightweight HTTP listener exposes
// /metrics on its own port for Prometheus to scrape.
var metricServer = new MetricServer(port: 9101);
metricServer.Start();

await app.RunAsync();
```

**`prometheus/prometheus.yml`** — scrape config added to `docker-compose.yml` as a `prometheus` container:

```yaml
scrape_configs:
  # ec-api runs as 3 replicas behind Docker's embedded DNS (round-robin A records).
  # A plain static target would only ever hit whichever single replica the connection
  # happens to resolve to. dns_sd_configs instead resolves ALL A records for "ec-api"
  # and scrapes each container individually, so metrics from every replica are captured.
  - job_name: ec-api
    dns_sd_configs:
      - names: ["ec-api"]
        type: A
        port: 8080
        refresh_interval: 15s

  - job_name: ec-notification
    static_configs:
      - targets: ["ec-notification:9101"]
```

**Gotcha hit during implementation:** with `deploy: replicas: 3` on `ec-api`, a static scrape target (`ec-api:8080`) resolves to only one replica's IP (connection reuse keeps hitting the same one), so traffic routed through `nginx` to the *other* replicas never showed up in Prometheus. Switching to `dns_sd_configs` (DNS service discovery) made Prometheus scrape all 3 replica IPs as separate targets, fixing it.

**Grafana:** Prometheus added as a data source (`http://prometheus:9090`), then a dashboard built manually in the UI (not provisioned as JSON — decided to keep it UI-based for this POC). Example PromQL used:

```
# Request rate (per endpoint)
sum(rate(http_requests_received_total[1m])) by (controller, action)

# 5xx error rate
sum(rate(http_requests_received_total{code=~"5.."}[1m]))

# p95 latency (per endpoint)
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, controller, action))
```

---

**TODO (roadmap #11, Distributed Tracing / OpenTelemetry):** `AsyncLocal<T>` / `Activity.Current` — ambient mechanism used by OpenTelemetry to propagate trace context automatically, same family of concept as `ICorrelationContext` in [8_CorrelationId.md](8_CorrelationId.md). Don't forget when that topic comes up.
