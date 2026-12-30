# 11. Observability (Correlating Logs + Metrics + Traces)

Status: Concept only — not implemented in the POC. The three underlying pillars (Loki, Prometheus, Tempo + Grafana) are already built (see [7_Logging.md](7_Logging.md), [9_Metrics.md](9_Metrics.md), [10_DistributedTracing.md](10_DistributedTracing.md)); this topic is the theory of *wiring them together*, deliberately left as theory-only for this POC.

---

## 1. Real Production Problem

Having logs, metrics, and traces as three separate tools doesn't automatically make a system "observable." The real problem: when something breaks, you need to move **between** signals fast —

- A metric dashboard shows a latency spike → need to jump to the *traces* happening during that spike to see which requests were slow.
- A trace shows a slow span → need to jump to the *logs* for that exact request to see the actual error/exception detail.
- A log shows an error → need to check *metrics* to know if it's one-off or a widespread pattern.

If each tool lives in its own silo with no shared identifier linking them, you're back to manually cross-referencing timestamps by eye — slow, error-prone, exactly the problem each individual pillar was supposed to solve.

**Observability = logs + metrics + traces correlated together**, not just three tools that happen to exist side by side.

---

## 2. Why Existing Design Fails

Having the three pillars without correlation fails in practice:

- **No shared ID across signals** — a log line, a trace span, and a metric data point for the same request have no common key linking them; you're stuck manually matching timestamps across three Grafana tabs.
- **Metrics tell you *something's* wrong, not *what*** — a p95 spike is a symptom; without jumping to the traces in that window, you're guessing which requests/endpoints caused it.
- **Traces tell you *where* time went, not *why*** — a slow span shows duration but not the exception message or business context; need the matching log line for that.
- **Three separate query languages/UIs** (LogQL, PromQL, TraceQL) — switching between them to manually cross-reference is slow exactly when speed matters most (an incident).

The fix isn't new infrastructure — it's **wiring**: trace ID embedded into logs, and exemplars linking metrics to traces, so you can click through from any one signal straight into the other two.

---

## 3. Architecture

```mermaid
flowchart LR
    REQ[Incoming Request] --> API[ec-api]
    API -->|Serilog JSON, includes traceId| LOKI[Loki]
    API -->|OTLP spans, includes traceId| TEMPO[Tempo]
    API -->|/metrics, exemplar = sample traceId| PROM[Prometheus]

    LOKI --> GRAF[Grafana]
    TEMPO --> GRAF
    PROM --> GRAF

    GRAF -.click exemplar dot.-> TEMPO
    GRAF -.paste traceId into search.-> LOKI
```

Same three backends already built, same single Grafana UI — the only addition is the `traceId` value flowing into all three outputs from the same request, instead of each pipeline being blind to the others. No new containers.

---

## 4. The Two Wiring Pieces

**1. Trace ID → logs.** Serilog currently enriches every log line with `CorrelationId` but not the OpenTelemetry `traceId`. A custom `ILogEventEnricher` reading `Activity.Current?.TraceId` would add it as a structured field. Once present, you can copy a Trace ID from a slow span in Tempo, paste it into Loki's search, and get the exact log lines for that exact request — no manual timestamp-matching.

```csharp
public class TraceIdEnricher : ILogEventEnricher
{
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var traceId = Activity.Current?.TraceId.ToString();
        if (traceId is not null)
        {
            logEvent.AddPropertyIfAbsent(
                propertyFactory.CreateProperty("TraceId", traceId));
        }
    }
}
```

`Activity.Current` is ambient (flows via `AsyncLocal<T>`, same mechanism as `ICorrelationContext` in [8_CorrelationId.md](8_CorrelationId.md)) — no manual passing needed.

**2. Exemplars → metrics-to-trace link.** A Prometheus histogram (e.g. `http_request_duration_seconds`) normally only stores aggregated counts/buckets — it forgets which specific request produced each number. An "exemplar" is Prometheus attaching one sample Trace ID to a histogram bucket ("here's a request that landed in the slow bucket, and its Trace ID was X"). Grafana then draws a clickable dot on the latency graph that jumps straight to that trace in Tempo.

**Grafana-only piece (no code):** a **derived field** configured on the Loki data source — a regex that extracts `TraceId` from the log line and turns it into a clickable link into the Tempo data source.

---

## 5. Honest Difficulty Assessment (why this stayed theory-only)

- **Trace ID → logs enricher**: trivial, ~10 lines, same pattern as the existing `CorrelationId` enricher. Low effort, real value.
- **Loki → Tempo derived field**: trivial, pure Grafana UI config, no code.
- **Exemplars**: genuinely fiddly for this stack. `prometheus-net`'s auto-tracking middleware (`UseHttpMetrics()`) doesn't expose exemplar hooks out of the box — would need manual histogram instrumentation (`.Observe(value, exemplar: ...)`), bypassing the free auto-instrumentation currently in use, plus a Prometheus server feature flag (`--enable-feature=exemplar-storage`) and a client-library version check. Decided this wasn't worth the plumbing for a POC — a real production nice-to-have, but low payoff here.

**Decision:** left as theory/notes only — the underlying pillars (Logging, Metrics, Tracing) are the parts worth having hands-on in this POC; the correlation wiring is a well-understood, low-risk addition that can be revisited later if needed.

---

## How AWS Provides This

**Amazon CloudWatch** (with X-Ray integration) does this natively at the platform level: CloudWatch Logs Insights can correlate with X-Ray trace IDs automatically, and X-Ray service maps pull in CloudWatch metrics — same three-pillar correlation, managed instead of self-wired.
