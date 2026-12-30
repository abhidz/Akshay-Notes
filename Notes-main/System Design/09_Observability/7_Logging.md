# 7. Logging 1.0 (Serilog -> Loki -> Grafana)

Status: done for EC.Api + EC.NotificationService. Verified end-to-end in Grafana (Oct 2026).

---

## 1. Real Production Problem

Current code: `Console.WriteLine($"[{CustomerId}] Screening: result = {outcome}")` in 6 services (25+ calls).

Question: "Why was customer X rejected?" The case crosses API, Onboarding saga, Participants, Screening and Notification, with multiple instances of each.

| Problem | Why it hurts |
|---|---|
| Logs live on each container's stdout | Must check every container one by one |
| Container restarts | Logs are lost |
| Same customer in 5 services | No single place to search |
| No levels | Everything is noise, can't filter errors |
| Message is a plain string | Can't query by field, only grep text |
| `CustomerId` is inside the text | Search is fragile |

---

## 2. Why Existing Design Fails

| What fails | What production needs |
|---|---|
| Free-text string | **Structured logging** (fields, not text) |
| No severity | **Log levels** (Debug, Information, Warning, Error, Fatal) |
| Stuck on each container, lost on restart | **Centralised storage** |
| Journey split across services | **Correlation** (same `CorrelationId` in every log of one flow) |

```text
Text:       [8f3a...] Screening: result = Hit
Structured: { Level: Warning, Service: Screening, CustomerId: 8f3a..., Outcome: Hit,
              Message: "Screening completed" }
```

- Message template stays constant: `"Screening completed for {CustomerId} with {Outcome}"`. Values become separate fields.
- Levels are controlled by config, so `Debug` can be turned on for one service without redeploy.
- Correlation: the saga `CorrelationId` already exists on messages, but it is not in the logs as a field yet.

---

## 3. Architecture

![Logging architecture](../images/7_logging-architecture.svg)

**Serilog:** .NET logging library. Code keeps using `ILogger`, Serilog is plugged in at startup (`Program.cs`) and provides structured output, sinks and enrichers.

- **Sink:** where logs go (console, file, Loki, Elasticsearch, CloudWatch).
- **Enricher:** adds fields to every log automatically (`CorrelationId`, `Service`, `MachineName`).

**Loki vs Grafana:** Loki is the storage (warehouse of logs), Grafana is the screen (search UI). Grafana has no data of its own and queries Loki. Same pair elsewhere: Elasticsearch + Kibana. Seq does both in one but is mostly .NET-world, not used much at product companies.

### Two shipping styles

| | Direct sink | Stdout + shipper |
|---|---|---|
| How | App pushes logs straight to the store (Serilog sink) | App prints JSON to stdout, an agent (Fluent Bit / Filebeat) collects and forwards |
| App knows the store? | Yes | No |
| Setup | Easier | Needs an extra agent |
| Used in | Local dev, small apps | Docker, Kubernetes, AWS production |

Analogy: direct sink = delivering the letter yourself, stdout + shipper = dropping it in a mailbox and the postman delivers.

Our choice: **stdout + shipper**. The app only prints JSON, the **Grafana Alloy** agent ships it to Loki (Promtail is deprecated in favor of Alloy). A direct Loki sink was tried first and dropped: it couples the app to Loki and needed a fragile `WriteTo` index override in compose.

### Tool choices (industry)

| Option | Notes |
|---|---|
| Elasticsearch + Kibana (ELK) | Very common, heavy locally |
| Datadog / Splunk | Very common, paid SaaS |
| **Grafana Loki + Grafana** | Common, light, chosen. Grafana is reused later for metrics and traces |
| CloudWatch / App Insights | Cloud-native managed |

Loki trade-off: indexes only labels (service, level), not full text, so it is cheaper, but queries use LogQL (differs from Kibana).

### Where things belong in the roadmap

- Logging (this topic): Serilog + store + search.
- Observability (#12, later): Grafana dashboards combining logs, metrics (Prometheus) and traces (OpenTelemetry). Not needed now.

---

## 4. Practical Implementation (scope)

Scope: **EC.Api + EC.NotificationService** (both in the CaseCreated flow). Other services are copy-paste later.

1. Loki, Grafana and Alloy containers in docker-compose.
2. EC.Api: Serilog, Console sink with JSON formatter.
3. NotificationService: same setup, plus a Dockerfile and compose service so Alloy can read its stdout.
4. Handlers log with `ILogger` structured templates, `CaseId` and `CorrelationId` as placeholders.
5. Create a case, search the `CorrelationId` in Grafana, confirm logs from both services appear.

Later (optional): Saga, Screening, Participants, CaseInvestigation.

---

## 5. .NET Code Mapping

```mermaid
flowchart LR
    API[ec-api] -->|JSON stdout| D[Docker logs]
    NS[ec-notification] -->|JSON stdout| D
    D --> A[Alloy]
    A --> L[Loki]
    G[Grafana] -->|LogQL| L
```

| Piece | Where | What it does |
|---|---|---|
| `UseSerilog` / `AddSerilog` | `Program.cs` (API / Notification) | Replaces the default logger, reads the `Serilog` section |
| `Serilog` section | `appsettings.json` | Levels, overrides, Console sink with `RenderedCompactJsonFormatter` |
| `UseSerilogRequestLogging` | API `Program.cs` | One structured line per HTTP request |
| `ILogger<T>` | Handlers | Application and Notification only use `Microsoft.Extensions.Logging`, no Serilog reference |
| `config.alloy` | `CoreApplication/alloy/` | Discovers containers, sets `service` label from the compose service, pushes to Loki |

```csharp
_logger.LogInformation(
    "Publishing CaseCreatedEvent. CaseId={CaseId} CorrelationId={CorrelationId}",
    caseCreatedEvent.CaseId, caseCreatedEvent.CorrelationId);
```

Query in Grafana: `{service=~"ec-api|ec-notification"} | json | CorrelationId="<id>"`.

Not done (later): `LogContext` / MassTransit consume filter to add `CorrelationId` to every log automatically, other services.

### Two kinds of lines you'll see in Grafana

Every log line in Loki comes from one of two sources, don't confuse them:

| Source | `SourceContext` | Who writes it |
|---|---|---|
| Auto request log | `Serilog.AspNetCore.RequestLoggingMiddleware` | `UseSerilogRequestLogging()` in `Program.cs`, one line per HTTP request (method, path, status, elapsed ms). No code needed, it's automatic. |
| Custom app log | Your class name (e.g. `EC.Application.Case...`) | Your own `_logger.LogInformation(...)` calls |

Grafana access: `http://localhost:3000` → Explore → Loki datasource.

Filter out the noisy auto request lines: `{service_name="ec-api"} != "RequestLoggingMiddleware"`
Filter to only your own logs: `{service_name="ec-api"} |= "SourceContext\":\"EC."`

## 6. Production Challenges

- Do not log PII or secrets (names, ID numbers, tokens). Mask them.
- Log volume costs money: keep `Information` in production, `Debug` only on demand.

## 7. Trade-offs

- Direct sink: simple but couples app to the store. Stdout + shipper: decoupled but needs an agent.
- Loki: cheap and light, but label-only indexing. ELK: powerful full-text search, heavy and costly.

## 8. How AWS Provides This

- Container stdout goes to **CloudWatch Logs** automatically (ECS/EKS agents), searched with **CloudWatch Logs Insights**.
- Optional: ship to OpenSearch (managed Elasticsearch) for richer search.
- Same concepts: structured JSON, log groups per service, correlation ID in every line.
