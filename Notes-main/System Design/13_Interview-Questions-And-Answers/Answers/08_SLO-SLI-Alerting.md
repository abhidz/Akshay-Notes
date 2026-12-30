# 08. SLO, SLI, Alerting: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 8)
Notes: [26_SLO-SLI-And-Alerting](../../09_Observability/26_SLO-SLI-And-Alerting.md), related: [9_Metrics](../../09_Observability/9_Metrics.md), [40_Observability-Of-Resilience](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

Honest scope: in my POC the metrics exist (prometheus-net on `ec-api`, scraped by Prometheus, dashboard in Grafana), and the SLO note defines two SLOs with PromQL. I have not wired Alertmanager or burn-rate rules in the repo, so "I would" is the right phrasing for alerts. Metric names differ by library: prometheus-net exports `http_request_duration_seconds_*` and `http_requests_received_total`, while the SLO note uses OpenTelemetry-style names. Use whatever names your instrumentation really exports (verify before copying a query).

---

## 1. 🔥 What SLIs and SLOs would you define for the checkout API?

**Say it:**
"I start from what the user cares about at checkout: can I pay, is it fast, and is my order really placed. So I pick four SLIs, each a ratio of good events over valid events. Availability: non-5xx responses over all valid checkout requests, SLO 99.9% over 30 days. Latency: share of checkout requests that complete under 800 ms, SLO 95% (and a looser one for p99, like 99% under 2 seconds). Correctness: share of accepted checkouts that end in a consistent order and payment state, with no lost or double charge, which I measure by reconciliation, SLO 99.99%. Freshness for the async part: share of orders for which the confirmation email or event is delivered within 60 seconds, SLO 99%. I measure at the load balancer or gateway because that is closest to the user. I count 4xx as good, since a declined card or a validation error is not our fault, but I track payment provider failures separately so they are visible."

**Why it's true:**
- Valid events: exclude health checks, internal calls, and bots.
- 99.9% over 30 days is about 43 minutes of full outage, or 60,000 bad requests per 60M (the numbers from my notes).
- Latency is a threshold SLI: needs a histogram bucket at the threshold (0.8 s), else you cannot compute it.
- A 200 can still be wrong. Correctness is checked by a reconciliation job between orders, payments and ledger, using the outbox and idempotency keys so retries do not double charge.
- Pick few SLOs. Three or four per critical journey beats twenty.

```promql
# Checkout availability SLI over 30d (names depend on your instrumentation)
1 - (
  sum(rate(http_requests_received_total{route="/checkout",code=~"5.."}[30d]))
  / sum(rate(http_requests_received_total{route="/checkout"}[30d]))
)

# Latency SLI: share under 800 ms (needs a le="0.8" bucket)
sum(rate(http_request_duration_seconds_bucket{route="/checkout",le="0.8"}[30d]))
/ sum(rate(http_request_duration_seconds_count{route="/checkout"}[30d]))
```

**More:** [26_SLO-SLI-And-Alerting.md, sections 1, 2 and 5](../../09_Observability/26_SLO-SLI-And-Alerting.md), [9_Metrics.md](../../09_Observability/9_Metrics.md), idempotency: [33_Idempotency-And-Safe-Retries.md](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md), metrics wiring: [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs)

**Trap:** *"Why not count 4xx as failures?"* → "Because they are client mistakes. But a sudden spike in 400 or 401 right after a deploy is a bug, so I alert on that change separately."

---

## 2. Explain an error budget and what a team should do when it is spent.

**Say it:**
"The error budget is 100% minus the SLO. It is the amount of failure the SLO allows, and it is what the team can spend on releases, experiments and risk. For a 99.9% SLO over 30 days, that is about 43 minutes of downtime, or 60,000 bad requests out of 60 million. It turns reliability versus speed into a shared, numeric argument instead of an opinion. The policy, agreed in advance with product, is: budget healthy means ship features and take risks. Budget nearly gone means slow down, smaller releases, stronger testing. Budget spent means freeze feature releases, and the team works only on reliability until it recovers. Exceptions are for security fixes and fixes that improve reliability. The key is it is agreed before the incident, so nobody negotiates in the heat of the moment."

**Why it's true:**
- Each extra nine is about 10x less budget and far more cost. 99% is about 7.2 hours per 30 days, 99.5% about 3.6 hours, 99.9% about 43 minutes, 99.99% about 4.3 minutes.
- Also a good sign: if you never spend any budget, the SLO may be too tight and you are over-investing or moving too slowly.
- Spent budget is judged over the rolling window, so recovery means the old bad period slides out or you get a long good period.
- A single big outage can consume the whole month, so deploy safety (canary, rollback) matters as much as steady-state quality.

```promql
# Budget remaining for a 99.9% SLO (1 = full budget, 0 = spent, negative = overspent)
1 - (
  (1 - (sum(rate(http_requests_received_total{code!~"5.."}[30d])) / sum(rate(http_requests_received_total[30d]))))
  / (1 - 0.999)
)
```

**More:** [26_SLO-SLI-And-Alerting.md, section 2](../../09_Observability/26_SLO-SLI-And-Alerting.md)

**Trap:** *"Product will not agree to a freeze."* → "Then the SLO is not a real objective. I escalate with the numbers, or relax the SLO honestly, but I do not keep an SLO that is ignored."

---

## 3. What do you alert on: CPU at 90% or error rate? Why?

**Say it:**
"Error rate, and more exactly the burn of the error budget, because that is a symptom: users are being hurt right now. CPU at 90% is a cause or a resource signal. It may be perfectly fine, a batch job running efficiently, or it may be an early warning, but by itself it does not tell me a user is affected, and I cannot say what to do at 3 am. So CPU goes on a dashboard, and maybe a ticket-level alert if it stays high for hours and is trending to saturation. Pages are for symptoms: error ratio, latency over the SLO, and the service being down. I use the causes, CPU, memory, pool use, to diagnose after the page."

**Why it's true:**
- Symptom-based alerts catch problems from causes you did not think of. Cause-based alerts only catch the ones you predicted.
- Exception: saturation that will cause an outage soon and has no symptom yet, like disk 95% full or DB connection pool near max. Those are ticket or low-urgency pages with a time-to-failure.
- Every page needs an action a human can take. If the answer is "wait and see", it is not a page.
- Use `for:` to ignore blips.

```yaml
- alert: EcApiHighErrorRate
  expr: |
    sum(rate(http_requests_received_total{code=~"5.."}[5m]))
      / sum(rate(http_requests_received_total[5m])) > 0.02
  for: 5m
  labels: { severity: page }
  annotations:
    summary: "ec-api 5xx above 2% for 5 minutes"
    runbook: "https://wiki/runbooks/ec-api-errors"
```

**More:** [26_SLO-SLI-And-Alerting.md, section 4](../../09_Observability/26_SLO-SLI-And-Alerting.md), [40_Observability-Of-Resilience.md (alert on symptoms)](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md)

**Trap:** *"Error rate is 0% but the service is down."* → "When traffic drops to zero the ratio is undefined. I also alert on `up == 0` and on request rate falling below a baseline."

---

## 4. The on-call gets 200 alerts a week and ignores them. How do you fix the alerting?

**Say it:**
"First, I treat it as an incident in itself, because ignored alerts mean real outages get missed. I export a week of alerts and classify each one: did it need a human, was it actionable, was it a duplicate? Then I apply a simple rule. Alerts that were not actionable are deleted or turned into a dashboard. Alerts that need action but not now become tickets, not pages. The remaining pages are rewritten to alert on symptoms and SLO burn, with `for:` durations so blips do not fire. I group and deduplicate in Alertmanager, so one outage makes one page, not fifty. Every page gets a runbook link and an owner. Then I track the signal ratio, pages that led to action, and review it in a weekly alert review. The target is a handful of pages per on-call shift, and nearly every one actionable."

**Why it's true:**
- Alert fatigue is a human-factor problem: the cost is the missed real alert.
- Burn-rate alerts replace many threshold alerts with one per SLO. Multi-window rules from the Google SRE workbook: burn rate about 14.4 over 1 hour and 5 minutes pages (2% of a 30-day budget gone in an hour), about 6 over 6 hours pages, about 1 over 3 days is a ticket.
- Inhibition: if the whole cluster is down, suppress per-service alerts.
- Routing: page for urgent, Slack or ticket for the rest, based on severity labels.

```yaml
# Alertmanager: group so one outage is one notification
route:
  group_by: [alertname, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: [ severity = "page" ]
      receiver: pagerduty
    - matchers: [ severity = "ticket" ]
      receiver: jira
```

**More:** [26_SLO-SLI-And-Alerting.md, section 4 (burn rate, runbook, checklist)](../../09_Observability/26_SLO-SLI-And-Alerting.md), [9_Metrics.md (Alertmanager in the architecture)](../../09_Observability/9_Metrics.md)

**Trap:** *"Management wants an alert for everything 'just in case'."* → "Then it goes to a dashboard or a log, not a pager. An alert that does not need a human is noise."

---

## 5. How do you set an SLO that is neither too loose nor impossible?

**Say it:**
"I start from data, not from wishes. I measure the current SLI over a few weeks, including bad weeks. Then I set the SLO slightly below what we really achieve, so it is a promise we usually keep with a little room. I also look at what users need: there is no point at 99.99% if users cannot tell the difference from 99.9%, because their own network or device is worse. I check the cost and the dependencies, since I cannot be more reliable than what I call. Then I run it for a quarter, look at how much budget we burned, and adjust: always meeting it with 90% budget left means too loose, constantly blown means too tight or the system needs investment. 100% is never right. And SLO stricter than the SLA, so we notice before the customer does."

**Why it's true:**
- Tight SLOs cost exponentially: each nine needs redundancy, more testing, faster detection.
- Use different SLOs per tier: checkout stricter than reports. Start with a few journeys.
- Internal SLO 99.9 vs external SLA 99.5, for example, so there is a buffer before penalties.
- Revisit regularly. Traffic, features and dependencies change.
- In my notes the rule is: start from the measured baseline, then set the target slightly below it.

**More:** [26_SLO-SLI-And-Alerting.md, section 5](../../09_Observability/26_SLO-SLI-And-Alerting.md)

**Trap:** *"We have no historical data."* → "Then I start with a modest provisional SLO, measure for 4 to 8 weeks, and say clearly it is provisional. A measured SLO beats a guessed one."

---

## 6. 🧠 A dependency has 99.9% availability. What is the best SLO you can promise for a service that calls three such dependencies?

**Say it:**
"If all three are in the critical path and failures are independent, availabilities multiply: 0.999 cubed is about 0.997, so 99.7%. That is the ceiling, before my own service's failures, deployments and bugs. So honestly I could promise around 99.5%, and I would not promise 99.9%. The math is also optimistic, because failures are not always independent, for example when they share a cloud region. To do better than the product of the parts, I change the design: make some dependencies non-critical with a fallback or cache, call them asynchronously through a queue so a failure is retried later, retry with backoff for transient errors, hedge or use redundant providers, and use circuit breakers so a bad one fails fast. Redundancy in parallel is the opposite formula: two independent 99.9% providers with failover give about 99.9999% for that hop."

**Why it's true:**
- Serial: A = a1 x a2 x a3 = 0.999^3 = 0.997003, so about 26 hours per year or about 2.2 hours per 30 days of risk. Check: 0.3% of 720 hours is about 2.2 hours.
- Parallel (any one is enough): 1 - (0.001 x 0.001) = 0.999999.
- Our own availability multiplies on top: if we are 99.95%, then 0.9995 x 0.997 = about 99.65%.
- Retries help only for transient failures and add load. Use backoff, jitter and idempotency.
- A fallback turns a dependency from critical to degraded: the order still goes through, the recommendations panel is empty.

```csharp
// Make a non-critical dependency degrade instead of failing the request
builder.Services.AddHttpClient<IRecommendationClient, RecommendationClient>()
    .AddResilienceHandler("reco", p =>
    {
        p.AddTimeout(TimeSpan.FromMilliseconds(300));
        p.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions());
    });
// caller: try { recos = await client.GetAsync(...); } catch { recos = []; }   // fallback
```

**More:** [34_Circuit-Breaker.md](../../08_HTTP-Resilience/34_Circuit-Breaker.md), [36_Fallback.md](../../08_HTTP-Resilience/36_Fallback.md), [31_Retry.md](../../08_HTTP-Resilience/31_Retry.md), [26_SLO-SLI-And-Alerting.md, section 2 (nines table)](../../09_Observability/26_SLO-SLI-And-Alerting.md), async via outbox: [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md)

**Trap:** *"The three calls are made in parallel. Does that change it?"* → "Parallel calls where all are still required do not change availability, it is still the product. Parallel only helps latency. It helps availability only when any one answer is enough."

---

### Quick recall
SLI is a ratio of good over valid events, SLO the target, SLA the contract. Checkout: availability, latency, correctness, freshness. Error budget is 100% minus SLO, with a pre-agreed policy. Alert on symptoms and burn rate, CPU is a dashboard. Fix alert fatigue by deleting, ticketing, grouping, runbooks. Set SLOs from the measured baseline. Three dependencies at 99.9% in series gives 99.7% at best, so promise about 99.5% or redesign with fallbacks, queues and redundancy.

Next: Topic 9, API Gateway and Rate Limiting.
