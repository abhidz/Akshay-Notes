# SLO, SLI and Alerting

## 1. What they are

"Is the API healthy?" needs a number the team agrees on, measured from the user's side.

| Term | Meaning | Example (Case Management) |
| --- | --- | --- |
| **SLI** (indicator) | A measurement | % of `GET /cases` requests that succeed in under 500 ms |
| **SLO** (objective) | The internal target for the SLI | 99.5% over 30 days |
| **SLA** (agreement) | A contract with penalties | "99.9% uptime or credit" |

SLI = speedometer, SLO = speed limit you set yourself, SLA = the fine if you break the promise. SLO should be stricter than SLA so you notice first.

An SLI is a ratio: `good requests / total requests`. Our `ec-api` already exports request counts and durations to Prometheus.

## 2. Error budget

Error budget = 100% minus SLO. It is the failure the SLO allows, and you spend it on releases and risk.

- 2M requests/day x 30 = 60M requests. SLO 99.5% -> budget 300,000 bad requests/month.
- SLO 99.9% -> budget 60,000 bad requests/month. Each extra nine is far tighter and far more expensive.

| SLO | Downtime per 30 days |
| --- | --- |
| 99% | ~7.2 hrs |
| 99.5% | ~3.6 hrs |
| 99.9% | ~43 min |
| 99.99% | ~4.3 min |

| Budget status | Team action |
| --- | --- |
| Plenty left | Ship features, take risks |
| Almost spent | Slow down, freeze risky releases, fix reliability |
| Used up | Stop feature work until reliability is back |

## 3. Four golden signals

| Signal | Question | Example |
| --- | --- | --- |
| Latency | How long do requests take? | p95 `GET /cases` 300 ms |
| Traffic | How much demand? | 20 req/s |
| Errors | How many fail? | 0.2% 5xx |
| Saturation | How full is the system? | DB pool 85%, CPU 70% |

- Use percentiles (p95, p99), not averages. Measure failed requests separately.
- Saturation predicts problems before they happen.
- **RED** for request-driven services (Rate, Errors, Duration). **USE** for resources (Utilization, Saturation, Errors).
- Prometheus already gives traffic, errors, latency. Saturation is the weakest signal today.

## 4. Alerting

- **Alert on symptoms, not causes.** CPU 80% is a dashboard; "users see errors" is an alert.
- **Every alert needs an action.** If nobody can act on it at 3 am, make it a dashboard or a ticket.
- **Page** = users hurt now or budget about to run out. **Ticket** = slow problem, fix in working hours.
- **Alert fatigue**: too many alerts get ignored, and real outages get missed.
- **Burn rate** = how fast you spend the error budget. 1 = budget lasts exactly the month. About 14 = gone in about 2 days, page now. 2 to 3 = ticket.
- Every alert links to a **runbook** (what it means, how to check, how to fix).

```yaml
- alert: EcApiHighErrorRate
  expr: |
    sum(rate(http_server_request_duration_seconds_count{status_code=~"5.."}[5m]))
      /
    sum(rate(http_server_request_duration_seconds_count[5m])) > 0.02
  for: 5m
  labels: { severity: page }
  annotations:
    summary: "ec-api 5xx rate above 2% for 5 minutes"
    runbook: "https://wiki/runbooks/ec-api-errors"
```

Metric names are illustrative; use the names your instrumentation exports. `for: 5m` avoids waking someone for a blip.

Checklist for a good alert: tied to user impact, clear action, uses `for:`, has a runbook, routed correctly (page vs ticket).

## 5. Two SLOs for Case Management (`EC.Api`)

| | SLO 1: Availability | SLO 2: Latency |
| --- | --- | --- |
| SLI | Non-5xx responses / all requests to user-facing endpoints | `GET /cases` and `GET /cases/{id}` requests under 500 ms / all such requests |
| Target | **99.5%** over 30 days | **95%** under 500 ms over 30 days |
| Budget | 300,000 bad requests/month at 2M/day | 5% of reads can be slower |
| Page when | Fast burn (budget gone in about 2 days) | Fast burn on slow requests |

Rules for defining them:

- Count only user-facing endpoints. Exclude health checks and internal calls.
- Do not count 4xx as failures: those are client mistakes, not service faults.
- Start from the measured baseline, then set the target slightly below it. A target nobody can meet is useless, and 100% is wrong.

```promql
# SLI 1: availability over 30d
1 - (
  sum(rate(http_server_request_duration_seconds_count{status_code=~"5.."}[30d]))
  / sum(rate(http_server_request_duration_seconds_count[30d]))
)

# SLI 2: share of requests under 500 ms (needs a 0.5s histogram bucket)
sum(rate(http_server_request_duration_seconds_bucket{le="0.5"}[30d]))
/ sum(rate(http_server_request_duration_seconds_count[30d]))
```

## Interview answer

> "I define SLIs from the user's view, like the share of requests that succeed under 500 ms. I set SLOs on them, for example 99.5% over 30 days, which gives an error budget. I alert on budget burn rate rather than raw CPU, page only when users are affected, and link every alert to a runbook. When the budget is spent we pause feature work for reliability."
