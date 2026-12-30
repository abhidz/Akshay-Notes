# 07. Logging, Metrics, Tracing, Observability: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 7)
Notes: [7_Logging](../../09_Observability/7_Logging.md), [8_CorrelationId](../../09_Observability/8_CorrelationId.md), [9_Metrics](../../09_Observability/9_Metrics.md), [10_DistributedTracing](../../09_Observability/10_DistributedTracing.md), [11_Observability](../../09_Observability/11_Observability.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

What my POC really has (verified in code and notes): Serilog JSON to stdout, Grafana Alloy to Loki, a `CorrelationIdMiddleware` in `ec-api`, prometheus-net metrics scraped by Prometheus, OpenTelemetry traces to Tempo with MassTransit spans across HTTP, outbox, RabbitMQ and consumer, and Grafana on top. What it does not have yet (the notes say so): TraceId in log lines, exemplars, sampling, and CorrelationId pushed into the notification service's log context. I say "in my POC" only for the first list.

---

## 1. 🔥 A customer says "my request failed at 2 pm yesterday". Starting from nothing, how do you find out why?

**Say it:**
"First I pin down what I can from the customer: user or tenant id, the endpoint or screen, the exact time with time zone, and any error text or request id the UI showed. If the UI shows a correlation id, I am done in one step: I search that id in the logs, and I get every line from every service for that request. If not, I narrow by time window, user id and endpoint in the log store, filter to errors, and pick the failing request. From there I take its trace id and open the trace, which shows which hop failed and how long each took. Then I check metrics for that window to see if it was one user or a wider incident: error rate, latency, a deploy, a dependency blip. Last I write down the cause and add whatever was missing, an alert or a log field, so next time it takes one minute."

**Why it's true:**
- Logs tell me what happened to this request, metrics tell me if it was widespread, traces tell me where the time or failure sat.
- Retention matters: "yesterday" must still be in hot storage. Typical is 7 to 30 days hot, longer and cheaper in archive.
- The pre-condition is that the id was captured at the front door and returned in the response, which is why the UI shows it on error screens.
- Query in my POC's stack: `{service=~"ec-api|ec-notification"} | json | CorrelationId="<id>"` in Grafana Loki.

```csharp
// Return the id on every response so support can quote it (from my CorrelationIdMiddleware)
context.Response.OnStarting(() =>
{
    context.Response.Headers["X-Correlation-Id"] = correlationId.ToString();
    return Task.CompletedTask;
});
```

**More:** [8_CorrelationId.md](../../09_Observability/8_CorrelationId.md), [7_Logging.md, section 5](../../09_Observability/7_Logging.md), [CorrelationIdMiddleware.cs](../../../../CoreApplication/EC.Api/EC.Api/Middleware/CorrelationIdMiddleware.cs), [Program.cs of EC.Api](../../../../CoreApplication/EC.Api/EC.Api/Program.cs)

**Trap:** *"The customer has no id and the request failed before it reached your code."* → "Then I look one layer out: gateway or load balancer logs, and CDN or WAF logs, by time and client IP. A 502 or 429 there never reaches the app."

---

## 2. Structured logging vs plain text: why does it matter at scale, and what do you never log?

**Say it:**
"Plain text is built for a human reading one file. At scale nobody reads, you query. With structured logging the message template stays constant and the values are separate fields, so I can ask for all `Level=Error` with `CustomerId=X` in service Y, count by field, and alert on it. With text I am writing regexes over millions of lines and every wording change breaks them. In .NET I use `ILogger` with message templates and Serilog as the engine, and I never use string interpolation in log calls, because that turns the values back into text and also allocates. What I never log: passwords, tokens, API keys, full card numbers, personal data such as national ids, or whole request bodies. I log ids, not payloads, and I mask or hash when I must."

**Why it's true:**
- Constant template means one template groups all occurrences. With interpolation every line is unique.
- Cost: structured JSON is bigger per line, but Loki-style stores index only labels, so cost stays reasonable.
- Secrets in logs are a real breach path: logs are widely readable and retained for weeks. Treat them as sensitive data.
- Use `[LogSensitive]`-style destructuring policies or Serilog's destructuring to exclude fields. Avoid `{@Request}` on objects that hold PII.
- Levels per environment from config: Information in prod, Debug on demand per service.

```csharp
// Good: template + fields, queryable
_logger.LogInformation("Publishing CaseCreatedEvent. CaseId={CaseId} CorrelationId={CorrelationId}",
    caseId, correlationId);

// Bad: unique string per call, values lost as fields, allocates every time
_logger.LogInformation($"Publishing CaseCreatedEvent {caseId}");
```

**More:** [7_Logging.md, sections 2, 5 and 6](../../09_Observability/7_Logging.md), [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs), [Security Basics: Secrets](../../05_Auth-And-Security/Security-Basics/06_Secrets.md)

**Trap:** *"How do you stop a developer logging PII by accident?"* → "Code review, a destructuring policy that drops known sensitive properties, and a scanner on the log pipeline that alerts on patterns like card numbers or JWTs."

---

## 3. How does a correlation / trace id travel across HTTP calls and across a message broker?

**Say it:**
"The rule is: generate at the entry point, carry in a header or message metadata, and restore on the other side. Over HTTP, the modern standard is the W3C `traceparent` header, `00-<trace-id>-<span-id>-<flags>`. In .NET the `HttpClient` instrumentation adds it on the outgoing call and ASP.NET Core instrumentation reads it on the incoming one, so it is mostly automatic with OpenTelemetry. Inside a process it flows through `Activity.Current`, which uses `AsyncLocal`, so it survives `await`. Over a broker the transport is not HTTP, but messages have headers too. MassTransit writes `traceparent` into the message headers on publish and reads it on consume, so the consumer's span joins the same trace. A business correlation id, like my `X-Correlation-Id`, I also put in the message body or headers explicitly. The thing people forget is the consumer's logs: the trace id continues, but you must push the id into the log context there too."

**Why it's true:**
- In my POC one trace covers HTTP, EF Core, outbox, RabbitMQ publish, and the notification consumer, verified in Tempo. The note lists seven spans over two services.
- Two separate concerns: propagation (header travels) and export (spans get sent). I once missed `.AddSource("MassTransit")`, so propagation worked but spans were not exported.
- With an outbox, the trace context is saved with the outbox row, so delivery later still joins the original trace. I saw `outbox send` and `outbox process` spans in the trace.
- Gap in my POC: `ec-notification` handler logs `CorrelationId` as a template property from the message, but does not push it into `LogContext` for every line. A MassTransit consume filter would fix that.

```csharp
// Consumer side: put the id on every log line of this message (consume filter body)
public async Task Send(ConsumeContext<CaseCreatedEvent> ctx, IPipe<ConsumeContext<CaseCreatedEvent>> next)
{
    using (LogContext.PushProperty("CorrelationId", ctx.Message.CorrelationId))
    {
        await next.Send(ctx);
    }
}
```

**More:** [10_DistributedTracing.md, section 3 and gotchas](../../09_Observability/10_DistributedTracing.md), [8_CorrelationId.md](../../09_Observability/8_CorrelationId.md), [EC.Api Program.cs (OpenTelemetry setup)](../../../../CoreApplication/EC.Api/EC.Api/Program.cs), [NotificationService Program.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Program.cs), [CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs)

**Trap:** *"Trace id vs correlation id: why both?"* → "Trace id is generated by the tracing system per request path. Correlation id is a business-level id that can span several traces, like a saga or a wizard, and it can be quoted by a human."

---

## 4. Logging cost is exploding. What do you cut and what do you keep?

**Say it:**
"I start by measuring: which services and which templates produce the most bytes. It is nearly always a few noisy sources. Then I cut in this order. First, drop or lower levels: Debug and Trace off in production, framework noise like `Microsoft.AspNetCore` and EF command text set to Warning. Second, remove health check and metrics-scrape request logs. Third, shrink the lines: no full payloads, no repeated large fields, no stack trace on expected errors. Fourth, sample repetitive success logs, for example one in 100, but never sample errors. Fifth, shorter retention for low-value logs and tiered storage for the rest. What I keep: all warnings and errors, one structured line per request with status and duration, audit and security events, and the business events I need to answer support questions. Anything I cut, I can still reproduce with traces and metrics, which are cheaper per question."

**Why it's true:**
- Cost drivers are ingest volume, index size and retention. Loki indexes labels only, so cardinality of labels matters more than line count there.
- Many requests produce 5 to 10 log lines. One request summary line plus errors usually carries the same information.
- Turn Debug on dynamically for one service for a short time via config, not by redeploy.
- Do not make logs the metrics system. If people count log lines to get error rates, build a metric instead.

```json
// appsettings.json: Serilog level overrides, quiet the framework
"Serilog": {
  "MinimumLevel": {
    "Default": "Information",
    "Override": { "Microsoft.AspNetCore": "Warning", "Microsoft.EntityFrameworkCore": "Warning", "System.Net.Http": "Warning" }
  }
}
```

**More:** [7_Logging.md, sections 5 and 6](../../09_Observability/7_Logging.md), [9_Metrics.md, section 2](../../09_Observability/9_Metrics.md)

**Trap:** *"Can you drop logs for successful requests entirely?"* → "I can drop most, but I keep the one summary line per request. Without it, a customer complaint about a request that returned 200 but was wrong has nothing to search."

---

## 5. Counter vs gauge vs histogram: give me a real metric for each in your API.

**Say it:**
"A counter only goes up, and I read it as a rate: requests total, errors total, `cases_created_total`. A gauge goes up and down and shows the current value: in-flight requests, DB pool in use, queue depth, memory. A histogram records observations into buckets, so I can compute percentiles: request duration is the classic one. In my API, the auto metrics from prometheus-net give me a request counter by method, controller, action and status code, and a duration histogram. The key rule: never alert on a raw counter value, always on `rate()` of it, because counters reset on restart."

**Why it's true:**
- Counter: `sum(rate(http_requests_received_total{code=~"5.."}[1m]))` is my 5xx rate. Counters survive restarts because `rate()` handles resets.
- Gauge: sampled at scrape time, so a short spike between scrapes is invisible. Use a histogram or max-style metric for spikes.
- Histogram: you choose the bucket edges. If your SLO is 500 ms, you need a bucket at 0.5 or the SLI cannot be computed. Percentiles come from `histogram_quantile` and are estimates, accurate to bucket width.
- Summary vs histogram: histograms aggregate across instances (sum buckets then quantile). Summaries do not, so I use histograms with 3 replicas.

```csharp
// prometheus-net custom metrics
static readonly Counter CasesCreated = Metrics.CreateCounter("cases_created_total", "Cases created");
static readonly Gauge InFlight = Metrics.CreateGauge("ec_inflight_requests", "Requests in progress");
static readonly Histogram CaseSaveSeconds = Metrics.CreateHistogram("case_save_seconds", "DB save time",
    new HistogramConfiguration { Buckets = Histogram.ExponentialBuckets(0.005, 2, 10) });

using (CaseSaveSeconds.NewTimer()) { await _db.SaveChangesAsync(ct); }
CasesCreated.Inc();
```

**More:** [9_Metrics.md, sections 3 and 5](../../09_Observability/9_Metrics.md), [EC.Api Program.cs (UseHttpMetrics, MapMetrics)](../../../../CoreApplication/EC.Api/EC.Api/Program.cs), [prometheus.yml](../../../../CoreApplication/prometheus/prometheus.yml)

**Trap:** *"Why not average the p95 across 3 replicas?"* → "Averaging percentiles is wrong. I sum the histogram buckets across replicas first, then take the quantile. My POC scrapes all 3 replicas with DNS service discovery for that reason."

---

## 6. Why are averages a bad latency metric? What do you track instead?

**Say it:**
"Because latency is not a bell curve, it has a long tail, and the average hides it. If 999 requests take 50 ms and one takes 10 seconds, the average is about 60 ms and looks healthy, but one user waited 10 seconds. Also, at scale a single page load makes many calls, so the slow tail hits most users: with a p99 of 1 second and 100 calls per page, about 63% of page loads see at least one slow call. So I track percentiles: p50 for the typical case, p95 and p99 for the tail, plus max in some cases. Percentiles over a time window and per endpoint, not across all endpoints mixed together. And I track errors separately, because failed requests are often fast and pull the numbers down."

**Why it's true:**
- 1 - 0.99^100 is about 63%, which is the tail amplification.
- A percentile needs enough samples: p99 over 50 requests means nothing.
- Failed requests (fast 500s) improve the average while users are suffering. Measure latency of successful requests and error rate separately.
- Bad bucket choices ruin histogram percentiles. Put buckets around the SLO threshold.
- Coordinated omission in load tests: if the tester waits for a slow reply before sending the next, it under-reports the tail.

```promql
# p95 per endpoint, 5 minute window (from my notes)
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, controller, action))
```

**More:** [9_Metrics.md, section 1 (p95 in simple words) and section 5](../../09_Observability/9_Metrics.md), [26_SLO-SLI-And-Alerting.md, golden signals](../../09_Observability/26_SLO-SLI-And-Alerting.md)

**Trap:** *"Is p99 always better than p95?"* → "Not always. p99 is noisier and needs more traffic. I show p50, p95 and p99 together, and base the SLO on the one users feel."

---

## 7. What is high-cardinality labeling and how did it take down (or could take down) Prometheus?

**Say it:**
"In Prometheus every unique combination of label values is its own time series, held in memory and indexed. Cardinality is the number of those series. If I put a high-cardinality value in a label, like user id, request id, email, a raw URL with ids in it, or a trace id, the series count explodes. Each series costs memory, in the range of a few kilobytes, so millions of series means gigabytes, slow queries, and eventually an out-of-memory crash and a restart loop. A classic mistake is labelling by raw path: `/cases/123`, `/cases/124`... is one series per case. The fix is to use the route template `/cases/{id}`, keep labels to bounded sets like method, route, status class, and put the high-cardinality detail in logs or traces instead. I also set a series limit and alert on `prometheus_tsdb_head_series` growth."

**Why it's true:**
- Series count is the product of label value counts. 5 methods x 200 routes x 10 status codes x 50 pods is 500,000 already.
- The approximate memory per series is a few KB (verify against your Prometheus version before quoting). The principle matters more than the number.
- Churn also hurts: pods with unique names recreated on every deploy create new series each time.
- prometheus-net and ASP.NET Core use the route pattern by default for controller and action labels. Custom labels are where people go wrong.
- Exemplars exist exactly to attach a trace id to a metric sample without making it a label. I did not build that, the note explains why it was deferred.

```csharp
// WRONG: one series per user
var c = Metrics.CreateCounter("orders_total", "orders", "userId");
c.WithLabels(userId).Inc();

// RIGHT: bounded labels only
var c2 = Metrics.CreateCounter("orders_total", "orders", "channel", "status");
c2.WithLabels("web", "ok").Inc();
```

**More:** [9_Metrics.md](../../09_Observability/9_Metrics.md), exemplar discussion in [11_Observability.md, section 4 and 5](../../09_Observability/11_Observability.md)

**Trap:** *"I need per-tenant metrics for billing."* → "For a few hundred tenants a tenant label is fine. For thousands, or for billing accuracy, I aggregate in a different store or from logs and events, not in Prometheus."

---

## 8. 🔥 Which metrics would you put on the first dashboard for a new API?

**Say it:**
"I follow the four golden signals, in RED form for a request-driven service. Rate: requests per second by route. Errors: 5xx percentage, and separately 4xx so I can see client trouble. Duration: p50, p95, p99 per route. Then saturation, which is the one people skip: CPU, memory, thread pool queue length, DB connection pool in use, and in-flight requests. Then the dependencies: DB query time, outbound HTTP latency and errors, queue depth and consumer lag if I use a broker. Add a deploy marker so I can see if a spike lines up with a release. The top row is the SLI, the thing users feel, and everything below is for diagnosis. In my POC dashboard I built request rate, 5xx rate and p95 per endpoint; saturation is the weakest part, as my own SLO note says."

**Why it's true:**
- .NET runtime metrics worth adding: GC pause and gen 2 count, thread pool queue length, working set. They explain latency when CPU looks low.
- Alert on symptoms from the top row, not on every panel.
- A dashboard nobody uses is waste. One page per service: top row for health, rest for diagnosis.
- Include "is it up": Prometheus `up` per target, since pull-based scraping gives this for free.

```promql
# Panels I would start with
sum(rate(http_requests_received_total[1m])) by (controller, action)                     # rate
sum(rate(http_requests_received_total{code=~"5.."}[1m])) / sum(rate(http_requests_received_total[1m]))  # error ratio
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))   # p99
```

**More:** [9_Metrics.md, section 5](../../09_Observability/9_Metrics.md), [26_SLO-SLI-And-Alerting.md, section 3](../../09_Observability/26_SLO-SLI-And-Alerting.md), [40_Observability-Of-Resilience.md (dashboard panels)](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md)

**Trap:** *"Where do 'is the business working' metrics go?"* → "A second row with business counters like cases created per minute. A flat line there with a healthy 200 rate is how you catch a silent failure."

---

## 9. Sampling traces: head vs tail sampling. What do you lose with each?

**Say it:**
"Storing every trace is too expensive at volume, so we sample. Head sampling decides at the start of the request, for example keep 5%, and passes the decision down in the trace flags so all services agree. It is cheap and simple, but it is blind: it decides before knowing if the request will fail or be slow, so I lose most of the rare, interesting traces. Tail sampling waits until the trace is complete, then decides: keep all errors, keep all slow ones, keep 5% of the rest. It gives much better traces, but every span of a trace must reach one collector instance, which needs memory and a routing layer, and it adds latency and operational cost. In practice I use head sampling at a low ratio for cost control in the SDK, or send everything to an OpenTelemetry Collector and tail-sample there, keeping errors and slow requests always."

**Why it's true:**
- Head: `ParentBasedSampler(TraceIdRatioBasedSampler(0.05))` in .NET. Parent-based keeps a distributed trace whole.
- Tail: the Collector `tail_sampling` processor. Needs trace-id-aware load balancing so all spans of a trace land on one collector, plus a decision wait window (for example 10 to 30 seconds).
- Metrics are never sampled. Compute rates and percentiles from metrics, use traces for examples.
- My POC exports every trace because volume is tiny. The note lists sampling as deferred, so I would not claim I ran it.

```csharp
// Head sampling in OpenTelemetry .NET: keep 5%, respect the caller's decision
.WithTracing(t => t
    .SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.05)))
    .AddAspNetCoreInstrumentation()
    .AddOtlpExporter());
```

**More:** [10_DistributedTracing.md, "Deferred" section](../../09_Observability/10_DistributedTracing.md), [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs)

**Trap:** *"With 5% head sampling, the customer's failing request has no trace."* → "Yes, that is the weakness. Logs with the correlation id still exist, and I can move to tail sampling or raise the rate for errors."

---

## 10. Logs, metrics, traces: which one tells you something is wrong, and which tells you why?

**Say it:**
"Metrics tell me something is wrong. They are cheap, aggregated, fast to alert on: error rate is up, p95 is up. Traces tell me where: which service or call in the path is the slow or failing one. Logs tell me why: the exception, the input, the business context on that one request. I move in that order during an incident: alert from a metric, narrow with traces, confirm with logs. The three only work together if they share an id. A trace id in the log lines and exemplars on the metrics let me click from one to the next. That wiring is what makes a system observable, versus just having three tools."

**Why it's true:**
- Alerting on logs is possible but expensive and fragile. Alerting on metrics is what they are for.
- A trace shows duration and structure, not the exception detail. A log has detail but no structure across services.
- My POC has all three backends in one Grafana: Loki, Prometheus, Tempo. The missing wiring, documented in my notes, is the trace-id enricher on Serilog, a Loki derived field to Tempo, and exemplars. The enricher is about ten lines.
- Cost ranking per unit of information: metrics cheapest, traces medium, logs most expensive at volume.

```csharp
// Serilog enricher that adds the active trace id (designed in my notes, not yet in the repo)
public class TraceIdEnricher : ILogEventEnricher
{
    public void Enrich(LogEvent e, ILogEventPropertyFactory f)
    {
        var id = Activity.Current?.TraceId.ToString();
        if (id is not null) e.AddPropertyIfAbsent(f.CreateProperty("TraceId", id));
    }
}
```

**More:** [11_Observability.md, sections 1 to 5](../../09_Observability/11_Observability.md), [9_Metrics.md](../../09_Observability/9_Metrics.md), [10_DistributedTracing.md](../../09_Observability/10_DistributedTracing.md)

**Trap:** *"Can traces replace logs?"* → "No. Spans can carry events and attributes, but unstructured detail, audit records and security events still belong in logs."

---

## 11. A request is slow but no single service looks slow. How do traces help find it?

**Say it:**
"This is the case where per-service dashboards lie, because each service looks fine on its own. The time is hiding in the gaps and in the call structure. I pull up the trace for a slow request and read the waterfall. I look for four things. First, a long gap between a parent span ending and the next child starting, which means queueing: thread pool starvation, connection pool wait, or a broker queue. Second, sequential calls that could be parallel, a staircase shape. Third, many small repeated spans, which is N+1 queries or chatty calls, each fast but 200 of them. Fourth, retries and timeouts: a span that is fine but repeated three times because a client retried. Then I compare a slow trace with a fast one for the same endpoint, and filter traces by duration to see what the slow ones share."

**Why it's true:**
- The EF Core instrumentation in my POC shows each SQL command as a span, so an N+1 appears as dozens of tiny repeated DB spans under one HTTP span.
- Async hand-offs through a broker show up as a time gap between publish and consume spans: that gap is queue wait, not processing.
- Wait time (connection pool, lock, thread pool) is invisible inside the service's own timers but visible as a gap in the trace.
- Clock skew between hosts can make a child appear to start before its parent. Do not over-trust sub-millisecond ordering across machines.
- Verified trace in my POC: `POST Case` 83.8 ms, outbox process, send 56 ms, consumer process 39 ms, SQL 5.5 ms. Reading it showed me most time was in messaging, not the DB.

```csharp
// Add a manual span around a suspicious step so it shows in the waterfall
private static readonly ActivitySource Source = new("EC.Api");

using var activity = Source.StartActivity("screening-lookup");
activity?.SetTag("case.id", caseId);
await _screening.CheckAsync(caseId, ct);
```

**More:** [10_DistributedTracing.md, section 5 (the verified trace)](../../09_Observability/10_DistributedTracing.md), [6_EF-Core-N-Plus-1.md](../../02_Database/6_EF-Core-N-Plus-1.md), [Timeouts](../../08_HTTP-Resilience/30_Timeouts.md)

**Trap:** *"The trace looks fine too."* → "Then the problem is before the first span or after the last: the load balancer queue, DNS, TLS, or the client. I compare edge or gateway timing with the first server span."

---

## 12. 🧠 How do you instrument a background consumer, where there is no incoming HTTP request?

**Say it:**
"No HTTP means the ASP.NET Core instrumentation never creates a span for me, so I have to make the unit of work explicit. For a message consumer the unit is one message. If I use MassTransit, it already creates a consume span and restores the `traceparent` from the message headers, I just need `.AddSource("MassTransit")` so it is exported. For a plain `BackgroundService` or a custom polling loop, I create my own `Activity` per item with `ActivityKind.Consumer`, link or parent it to the producer's context if the message carries it, and tag it with message id and queue. For logs I push the correlation id into the log scope for that message. For metrics I expose a standalone metrics port, since there is no Kestrel, like my notification service does on 9101, and I track messages processed, failures, processing duration, and queue depth or lag. And I make sure to record exceptions on the span and the counter, otherwise a failing consumer looks healthy."

**Why it's true:**
- A consumer with no traffic has no metrics. Add a heartbeat style metric, such as last-processed timestamp, so silence is detectable.
- Queue depth and age of the oldest message are the saturation signal for consumers. Rising depth with flat throughput means the consumer is falling behind.
- Retries and poison messages: count them, and alert on the error queue size.
- In my POC the notification service is a worker with no Kestrel: it registers OpenTelemetry with `AddSource("MassTransit")` and starts a `MetricServer` on port 9101, and Prometheus scrapes it. That is verified in its `Program.cs`.
- Honest gap: its logs do not get the correlation id pushed into `LogContext` automatically yet.

```csharp
public class Worker(IQueueClient queue, ILogger<Worker> log) : BackgroundService
{
    static readonly ActivitySource Source = new("EC.NotificationService");
    static readonly Counter Processed = Metrics.CreateCounter("msgs_processed_total", "ok/fail", "result");
    static readonly Histogram Duration = Metrics.CreateHistogram("msg_processing_seconds", "per message");

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await foreach (var msg in queue.ReadAsync(ct))
        {
            ActivityContext.TryParse(msg.TraceParent, null, out var parent);
            using var activity = Source.StartActivity("process message", ActivityKind.Consumer, parent);
            using var _ = log.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = msg.CorrelationId });
            using (Duration.NewTimer())
            {
                try { await HandleAsync(msg, ct); Processed.WithLabels("ok").Inc(); }
                catch (Exception ex)
                {
                    activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
                    log.LogError(ex, "Failed {MessageId}", msg.Id);
                    Processed.WithLabels("fail").Inc();
                    throw;
                }
            }
        }
    }
}
```

**More:** [NotificationService Program.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Program.cs), [CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs), [10_DistributedTracing.md, section 4](../../09_Observability/10_DistributedTracing.md), [9_Metrics.md, section 5](../../09_Observability/9_Metrics.md), [5_Error-Queue-And-Retry.md](../../07_Messaging/5_Error-Queue-And-Retry.md)

**Trap:** *"How do you know the consumer is stuck and not just idle?"* → "Queue depth and oldest-message age rising, plus no `msgs_processed_total` increase. Idle means an empty queue, stuck means a non-empty queue with no progress."

---

### Quick recall
2 pm failure: id first, then logs, then trace, then metrics for scope. Structured templates, never interpolate, never log secrets or PII. Trace context travels in `traceparent`, in HTTP headers and broker headers, via `Activity` and `AsyncLocal`. Cut log cost by level, noise and payload, keep errors and summaries. Counter rate, gauge now, histogram percentiles. Averages hide the tail. Cardinality is series count: no ids in labels. First dashboard is golden signals plus dependencies. Head sampling is cheap and blind, tail is smart and heavy. Metrics say what, traces say where, logs say why. Slow with no slow service: look at gaps, staircases, repeats. Consumers: explicit span per message, own metrics port, lag.

Next: Topic 8, SLO, SLI, Alerting.
