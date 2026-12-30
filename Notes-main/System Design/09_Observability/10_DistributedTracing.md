# 10. Distributed Tracing (OpenTelemetry + Tempo)

Status: Implemented and verified end-to-end (Oct 2026) — ec-api + ec-notification instrumented, Tempo trace storage, Grafana Explore verified showing a single trace spanning both services (HTTP → Outbox → RabbitMQ → consumer).

---

## 1. Real Production Problem

Logs (Loki) tell you *what* happened on one request, in isolation. Metrics (Prometheus) tell you *how the system behaves in aggregate*. Neither answers:

- "This one `POST /Case` call took 400ms — where did the 400ms actually go?" Was it the DB write? The outbox? Waiting on RabbitMQ? The downstream `ec-notification` consumer?
- "Did `ec-notification` even receive the event I just published from `ec-api`?" — with just logs, you'd have to manually match a `CorrelationId` across two separate log streams by eye.
- In a system with many services calling each other, a single user action can fan out across 3, 5, 10 services. Logs/metrics are per-service islands; nothing stitches the whole journey together automatically.

A **trace** is that missing piece: one request, followed across every service and every internal step it touches, with exact timing for each step — a request's full "flight path," end to end.

---

## 2. Why Existing Design Fails

Trying to reconstruct a request's journey from logs + `CorrelationId` alone breaks down:

- **Manual correlation, no timing breakdown:** `CorrelationId` (see [8_CorrelationId.md](8_CorrelationId.md)) lets you grep/filter logs across services for the same request, but you still have to mentally stitch timestamps together yourself — no automatic parent/child relationship, no visual timeline.
- **No causality graph:** logs are a flat list of lines. A trace is a *tree* — "this DB query happened inside this HTTP request, and this RabbitMQ publish happened inside that outbox delivery, which happened inside the DB write" — a structure logs don't naturally capture.
- **Doesn't scale past 2 services:** manually eyeballing two log streams side-by-side barely works for a toy demo; it's unusable once a request touches 5+ services.

---

## 3. Architecture

```mermaid
flowchart LR
    subgraph ec-api
        A[POST /Case] --> B[EF Core: write Case + Outbox row]
        B --> C[Outbox delivery service: send to RabbitMQ]
    end
    C -->|traceparent header on message| D[RabbitMQ]
    D --> E[ec-notification: consume CaseCreatedEvent]
    subgraph ec-notification
        E --> F[Process notification]
    end

    A -.->|OTLP export| G[Tempo]
    C -.->|OTLP export| G
    E -.->|OTLP export| G
    F -.->|OTLP export| G
    G --> H[Grafana Explore - TraceQL]
```

**Core idea — spans + trace context:** every unit of work (an HTTP request, a DB call, a message publish, a message consume) becomes a **span** with a start time, duration, and attributes. Spans are linked into a tree via a shared **Trace ID** plus parent/child **Span IDs** — this is the **W3C Trace Context** standard (`traceparent` header: `00-<trace-id>-<span-id>-<flags>`).

**How it crosses process boundaries:** the `traceparent` isn't just an HTTP header — it propagates through *any* transport that carries headers/metadata, including RabbitMQ message headers. MassTransit does this automatically (built-in support, zero extra packages) — so a trace that starts in `ec-api`'s HTTP request keeps the *same* Trace ID all the way through the outbox, the RabbitMQ message, and into `ec-notification`'s consumer. That's what makes one Grafana trace view show spans from two completely separate containers/processes.

**Ambient propagation inside a process:** `.NET`'s `System.Diagnostics.Activity` class (what OpenTelemetry's SDK is built on) uses `AsyncLocal<T>` under the hood — same ambient-context mechanism as `ICorrelationContext` in [8_CorrelationId.md](8_CorrelationId.md) — so the "current span" flows automatically through `async`/`await` calls without manually passing it as a parameter everywhere.

### Why Tempo (not just "Grafana")

Grafana is only the UI — it has no storage of its own (same as Loki/Prometheus). **Tempo** is Grafana Labs' trace storage backend: receives spans over OTLP (gRPC/HTTP), stores them, and answers queries (`TraceQL`) that Grafana's Explore view sends it. Same "one Grafana, many data sources" pattern used for Loki (logs) and Prometheus (metrics).

### Alternatives to Tempo

| Option | Notes |
|---|---|
| **Tempo** | Grafana Labs, open source, cheap (object storage, no big index) — our choice, consistent with already using Loki/Prometheus/Grafana. |
| **Jaeger** | Older, very common open-source alternative, own UI (not Grafana-based). |
| **Zipkin** | Even older, simpler, less actively developed today. |
| **Datadog APM / New Relic / Honeycomb** | Paid SaaS — same OTLP data, much richer UI (flame graphs, service maps, smarter search). Since OpenTelemetry is vendor-neutral, swapping to one later is just an exporter endpoint change, not a code rewrite. |
| **AWS X-Ray** | AWS-native equivalent — see below. |

---

## 4. Practical Implementation

1. Add OpenTelemetry NuGet packages to `EC.Api` and `EC.NotificationService`: `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.AspNetCore` (ec-api only), `OpenTelemetry.Instrumentation.Http`, `OpenTelemetry.Instrumentation.EntityFrameworkCore`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`.
2. Register `AddOpenTelemetry().WithTracing(...)` in both `Program.cs` files, naming each service via `ConfigureResource(r => r.AddService("ec-api"))` / `"ec-notification"` (sets the `service.name` attribute — without it every trace shows as `unknown_service:dotnet`).
3. Explicitly `.AddSource("MassTransit")` — OpenTelemetry only *exports* spans from `ActivitySource`s you register; MassTransit's own spans live under a source literally named `"MassTransit"` and are silently dropped otherwise (propagation still works, but the spans wouldn't show up in Tempo).
4. Add a `tempo` container to `docker-compose.yml` with a `tempo.yaml` config (OTLP receivers on 4317/grpc + 4318/http, local-disk storage) and an OTLP exporter endpoint (`http://tempo:4317`) in both services.
5. Provision Tempo as a Grafana data source (`grafana/provisioning/datasources/tempo.yml`), same pattern as the existing `loki.yml`/`prometheus.yml`.
6. Verify in Grafana → Explore → Tempo → Search, filter by `service.name` + span name, open a Trace ID to see the waterfall.

---

## 5. .NET Code Mapping

**ec-api** (`Program.cs`):

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService("ec-api"))
    .WithTracing(tracing => tracing
        .AddSource("EC.Api")          // custom ActivitySource, for manual spans later
        .AddSource("MassTransit")     // exports MassTransit's own publish/consume spans
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://tempo:4317")));
```

**ec-notification** (`Program.cs`) — worker service, no Kestrel pipeline, so no `AddAspNetCoreInstrumentation()`:

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService("ec-notification"))
    .WithTracing(tracing => tracing
        .AddSource("EC.NotificationService")
        .AddSource("MassTransit")
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://tempo:4317")));
```

**`tempo/tempo.yaml`**:

```yaml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
        http:

storage:
  trace:
    backend: local
    local:
      path: /tmp/tempo/traces
    wal:
      path: /tmp/tempo/wal
```

**`docker-compose.yml`** — `tempo` service (dev-only workaround noted inline):

```yaml
tempo:
  image: grafana/tempo:2.6.1
  container_name: tempo
  # Tempo's image runs as a non-root user by default, but a fresh named volume is root-owned,
  # so it can't mkdir into it. Run as root here (local dev only, not a production practice).
  user: "0:0"
  command: ["-config.file=/etc/tempo.yaml"]
  volumes:
    - ./tempo/tempo.yaml:/etc/tempo.yaml:ro
    - ec-tempo-data:/tmp/tempo
  ports:
    - "3200:3200"
    - "4317:4317"
```

**`grafana/provisioning/datasources/tempo.yml`**:

```yaml
apiVersion: 1

datasources:
  - name: Tempo
    uid: tempo
    type: tempo
    access: proxy
    url: http://tempo:3200
```

**Gotchas hit during implementation:**

- **Tempo permission denied on startup** (`mkdir /tmp/tempo/traces: permission denied`) — Tempo's image runs as non-root (UID 10001) but Docker creates named volumes owned by root. Fixed locally via `user: "0:0"` (not how you'd do it in production — there you'd use an init container to `chown` the volume instead).
- **MassTransit spans missing from Tempo even though propagation worked** — forgot `.AddSource("MassTransit")`. Propagation (the `traceparent` header on the RabbitMQ message) and *export* (which spans actually get sent to Tempo) are two separate concerns — easy to assume one implies the other.
- **All traces showed `unknown_service:dotnet`** — forgot `ConfigureResource(r => r.AddService(...))`. Without it, every trace from every service looks identical in Tempo/Grafana — you can't tell `ec-api` traces from `ec-notification` traces.
- **"Nothing shows up" turned out to be a UI mix-up, not a pipeline bug** — querying Tempo's raw API directly (`curl http://localhost:3200/api/search?tags=`) showed traces *were* arriving; the dashboard was just pointed at the wrong data source (Prometheus Explore, not Tempo Explore). Lesson: when a backend "shows nothing," query its raw API directly before assuming the pipeline itself is broken.
- **Noisy background spans in the trace list** (`EC_POC_DB` every 1-2s, `GET /metrics` periodically) — not bugs. `EC_POC_DB` is MassTransit's EF Outbox delivery service polling the outbox table on its own interval; `GET /metrics` is Prometheus's own scrape hitting the instrumented ASP.NET Core pipeline. Filter by span name (e.g. `POST Case`) to cut through this noise.

**What the final verified trace looked like** (one Trace ID, 7 spans, both services):

```
ec-api: POST Case (83.8ms)
 └─ outbox send (1.16ms)
     └─ outbox process (83.5ms)
         └─ EC.Message.CaseCreatedEvent send (56.16ms)
             └─ ec-notification: receive (...)
                 └─ EC.NotificationService: process (39.19ms)
ec-api → sqlserver EC_POC_DB (5.48ms)
```

This confirms the whole chain — HTTP request → EF Core write → MassTransit outbox → RabbitMQ publish → cross-process consume — is captured under a single correlated trace.

---

## Deferred (not covered yet)

- **Sampling** — exporting every single trace isn't realistic in production (cost/storage); needs head-based or tail-based sampling strategy.
- **Trace-log correlation** — embedding the active `traceId` into Serilog log lines so you can jump from a Loki log line straight to its Tempo trace (ties Logging + Tracing together).

---

## How AWS Provides This

**AWS X-Ray** — managed tracing service, same W3C-compatible trace-context model. The X-Ray SDK/daemon instruments your app similarly to the OpenTelemetry SDK here, and API Gateway/Lambda/ALB can inject trace headers automatically across AWS-managed services. Conceptually the same "spans + trace ID" model as Tempo, just AWS-hosted/managed instead of self-run.
