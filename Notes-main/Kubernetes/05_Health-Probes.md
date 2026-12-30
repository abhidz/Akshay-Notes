# 05. Health probes

## Problem
The container is running, but the app is hung, or still starting. Kubernetes can't tell unless you give it a way to check.

## Why we need it
Kubernetes only knows that the **process is running**, not that the app is **working**. A cashier at the counter may be asleep or still setting up.

| Situation | Without probes | With probes |
|---|---|---|
| App is hung, process still alive | Stays broken until a manual restart | Liveness restarts it |
| New Pod is still starting | Gets traffic too early, users see errors | Readiness holds traffic back |
| One Pod can't reach the database | Keeps receiving requests and failing | Readiness sends traffic elsewhere |
| Very slow startup | Liveness may kill it repeatedly | Startup probe gives it time |

## What
A **probe** is a check Kubernetes runs again and again on your container, usually by calling a URL.

| Probe | Question | If it fails |
|---|---|---|
| Liveness | Is the app stuck? | **Restarts** the container |
| Readiness | Can it take requests now? | **Stops sending traffic**, no restart |
| Startup | Has it finished starting? | Holds back the other two; restarts if it never succeeds |

## The two endpoints and their purpose
One pair per API, not one per controller or action.

| Endpoint | Purpose | What it checks | Returns |
|---|---|---|---|
| `/health/live` | Is the app stuck? | Nothing | 200 whenever the app can respond; a hung or crashed app gives no response |
| `/health/ready` | Can it take requests now? | Must-haves only, plus your own logic | 200 or 503 |

For `ready`, ask: "Without this, can I still do my main job?" Database: include. Email: leave out. Keep checks fast.

Custom logic example (`ProductCache.IsLoaded` is your own flag):

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("cache",
        () => ProductCache.IsLoaded
            ? HealthCheckResult.Healthy()
            : HealthCheckResult.Unhealthy("Cache still loading"),
        tags: ["ready"]);
```

## Who calls these endpoints

| Caller | What it does on failure |
|---|---|
| Kubernetes probes | Restarts the container (live) or stops traffic (ready) |
| AWS ALB / ECS | Stops traffic or replaces the task |
| Docker `HEALTHCHECK` | Marks the container `unhealthy` |
| Monitoring tools | Sends an alert |

Kubernetes ignores Docker's `HEALTHCHECK` and uses its own probes.

## Step 1: create the endpoints (.NET, Program.cs)
This code **adds** the two URLs and decides what each one checks.

NuGet package for the database check: `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore`

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<OrderDbContext>(tags: ["ready"]);

var app = builder.Build();

// liveness: only "is the process responding?", runs no checks
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });

// readiness: includes the database
app.MapHealthChecks("/health/ready", new HealthCheckOptions { Predicate = c => c.Tags.Contains("ready") });
```

## Step 2: tell Kubernetes to call them (deployment.yaml)
This YAML (under the container) says **which URL to call, how often**, so Kubernetes can decide what to do with the result.

```yaml
          startupProbe:
            httpGet: { path: /health/live, port: 8080 }
            periodSeconds: 5
            failureThreshold: 30     # up to 150 seconds to start
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
            periodSeconds: 5
```

## Watch out
**Don't check the database in liveness.** If the database goes down, every Pod restarts again and again, and restarting doesn't fix the database.

## Interview Q&A
**Liveness vs readiness?** Liveness failure restarts the container; readiness failure only removes the Pod from the Service's traffic.

**Why a startup probe?** So a slow-starting app isn't killed by the liveness probe.

**How do probes help deployments?** In a rolling update, traffic goes to a new Pod only after it is ready.
