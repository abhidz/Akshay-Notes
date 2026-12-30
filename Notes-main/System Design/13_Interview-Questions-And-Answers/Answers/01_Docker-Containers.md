# 01. Single Server, Docker, Containers: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 1)
Notes: [1_Docker](../../01_Foundations/1_Docker.md), [2_Docker-Deep-Dive](../../01_Foundations/2_Docker-Deep-Dive.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

---

## 1. 🔥 Monolith on one VM, traffic growing. Scaling order?

**Say it:**
"First I measure, because the fix depends on the bottleneck. I look at CPU, memory, p95 latency, DB connection count and slow queries. Usually the first wins are free: fix the worst queries, add indexes, add output or Redis caching. If the box is truly saturated, I scale vertically, because it is a five-minute change with zero code risk. Next I move the database off the app VM so they stop fighting for memory. Then I put a load balancer in front of two or more identical app instances, which forces me to make the app stateless (sessions, files, cache out of process). After that comes read replicas, a queue for slow work, and only at the very end sharding. Before each step I want a number that says this step will help, not a guess."

**Why it's true:**
- Vertical first is cheap, but it has a ceiling and is a single point of failure.
- Splitting DB from app is the biggest single jump for most monoliths.
- Horizontal scaling only works after state is externalised.
- Each step adds operational cost. Do the cheapest step that clears the measured bottleneck.

**Trap:** *"What if CPU is low but latency is high?"* → "Then the app is waiting, not working. I look at DB waits, locks, thread pool starvation, or a slow downstream call. More instances will not fix that."

---

## 2. Container works locally, crashes in the cluster, no useful log

**Say it:**
"I start with what the platform knows, not the app. `kubectl describe pod` gives me the exit code and events. 137 means OOMKilled, 139 is a segfault, 143 is SIGTERM, and I also see failed probes or image pull problems. Then `kubectl logs --previous` for the crashed instance. If there is still no log, I suspect the app dies before logging is configured, so I use a bootstrap logger and make sure I log to stdout, not a file inside the container. Then I diff config: env vars, secrets, connection strings, file paths. Last resort, I run the same image locally with the cluster's env, or attach an ephemeral debug container with `kubectl debug`."

**Why it's true:**
- Containers log to stdout/stderr, and the runtime collects that. A log file in the container disappears with it.
- Most "works on my machine" crashes are config: missing env var, wrong connection string, unreachable DB, wrong case in a Linux file path.
- A liveness probe that fails too early makes Kubernetes kill a healthy but slow-starting app, and it looks like a crash.

```csharp
// Program.cs: catches crashes that happen during startup
Log.Logger = new LoggerConfiguration().WriteTo.Console().CreateBootstrapLogger();
try { /* build and run host */ }
catch (Exception ex) { Log.Fatal(ex, "Host terminated during startup"); throw; }
finally { Log.CloseAndFlush(); }
```

**Trap:** *"Logs are empty and the pod restarts every 30 seconds."* → "That pattern is usually a liveness probe killing it. I check probe path, timeout and `initialDelaySeconds`, or add a startup probe."

---

## 3. Why not SQL Server in a container in production, and when is it fine?

**Say it:**
"A database is state, and containers are built to be thrown away. In production I need durable storage with predictable IOPS, HA, backups, patching and vendor support. Doing that for SQL Server in containers means persistent volumes, storage classes, Always On across pods, and a team that can operate it at 3 AM. A managed service like Azure SQL does all of that for me. It is fine in dev, in CI with Testcontainers where I want a throwaway database per test run, and in cases where the team has real Kubernetes data expertise and an operator."

**Why it's true:**
- Data lives in a volume. Lose or misconfigure the volume and you lose data.
- Pod rescheduling means a database restart and failover, which is not free.
- Storage latency through network-attached volumes can hurt DB performance.
- The honest framing: it is not impossible, it is rarely worth the operational risk.

**Trap:** *"So you would never do it?"* → "I would if the constraint was on-prem with no managed option and we had the skills. Without that constraint, managed wins on risk."

---

## 4. Keeping image size and build time down for a .NET service

**Say it:**
"Multi-stage build. The SDK image builds and publishes, and the final image is only the small ASP.NET runtime image. I copy the `.csproj` files first and run `dotnet restore` as its own layer, so the restore layer is cached until dependencies change, and code changes only rebuild the later layers. I add a `.dockerignore`, run as a non-root user, and consider the chiseled or Alpine runtime images for a smaller footprint."

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Orders.Api/Orders.Api.csproj", "Orders.Api/"]
COPY ["Orders.Domain/Orders.Domain.csproj", "Orders.Domain/"]
RUN dotnet restore "Orders.Api/Orders.Api.csproj"        # cached layer
COPY . .
RUN dotnet publish "Orders.Api/Orders.Api.csproj" -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app .
USER app                                                 # non-root
ENTRYPOINT ["dotnet", "Orders.Api.dll"]
```

**Why it's true:**
- SDK image is roughly 800 MB, runtime image roughly 200 MB or less. No compilers in production also shrinks the attack surface.
- Docker caches layers top-down. Anything that changes often (source) goes last.
- `.dockerignore` stops `bin/`, `obj/` and `.git` from busting the cache and bloating the context.

**Trap:** *"Why not just publish on the build server and copy the output in?"* → "That works, but then the build depends on that machine's SDK. Multi-stage makes the build reproducible anywhere."

---

## 5. Container gets OOM-killed. How do .NET GC and container limits interact?

**Say it:**
"Since .NET Core 3 and later the GC reads the cgroup limit. By default the GC heap hard limit is 75% of the container memory limit, and the rest is left for non-GC memory such as thread stacks, native libraries and buffers. If total process memory crosses the container limit, the kernel kills it with exit code 137. So I check three things. First, is the limit too low for the workload? Second, is there a managed leak, like a static cache, or event handlers that are never unsubscribed? Third, Server GC: with many cores it creates a heap per core and uses much more memory, so in a small container I often switch to Workstation GC or set `DOTNET_GCHeapHardLimit`. To investigate I use `dotnet-counters` for live GC numbers and `dotnet-gcdump` or `dotnet-dump` for what is holding memory."

**Why it's true:**
- With no limit set, the runtime sees host memory and the GC happily grows. The container then gets killed by a node-level OOM.
- A high number of Gen 2 collections plus steadily growing heap points to a leak, not a limit problem.
- Memory request is for scheduling, memory limit is the kill line. Set both deliberately.

```bash
dotnet-counters monitor -p 1 System.Runtime   # gc-heap-size, gen-2-gc-count, working-set
```

**Trap:** *"Heap is only 300 MB but the container has a 512 MB limit and still dies."* → "Working set is more than heap. Thread stacks, native memory, large buffers and the GC's own overhead count toward the limit."

---

## 6. Config and secrets so the same image runs in dev, test and prod

**Say it:**
"Build once, deploy the same image everywhere, and inject everything environment-specific from outside. .NET configuration already supports this: `appsettings.json` holds safe defaults, environment variables override them, and secrets come from a vault such as Azure Key Vault or from Kubernetes secrets mounted at runtime. Nothing secret is baked into the image or committed to git. In config, double underscore maps to nesting, so `ConnectionStrings__Default` overrides `ConnectionStrings:Default`."

```csharp
builder.Configuration
    .AddJsonFile("appsettings.json")
    .AddEnvironmentVariables()                       // overrides JSON
    .AddAzureKeyVault(new Uri(vaultUri), new DefaultAzureCredential());

builder.Services.AddOptions<PaymentOptions>()
    .BindConfiguration("Payment")
    .ValidateDataAnnotations()
    .ValidateOnStart();                              // fail fast if config is wrong
```

**Why it's true:**
- If the image differs per environment, then what you tested is not what you shipped.
- Anyone who can pull the image can read secrets baked into it, even after you delete the layer's file in a later layer.
- `ValidateOnStart` turns a bad config into a startup failure, not a 2 AM runtime failure.

**Trap:** *"Kubernetes Secrets are just base64. Are they safe?"* → "No, base64 is encoding. I enable encryption at rest and tight RBAC, or better, pull from a vault with managed identity."

---

## 7. 🧠 Containers are stateless. Where does state go, and what breaks on replacement?

**Say it:**
"Anything I need after the container dies has to live outside it. Business data goes to SQL Server. Sessions and shared cache go to Redis. Uploaded files go to blob storage, not local disk. Background work goes to a durable queue, not an in-memory list. What breaks when I forget: in-memory sessions log users out, local files vanish or differ per instance, in-memory queued jobs are lost, and the one people miss is ASP.NET Data Protection keys. By default they are stored per instance, so a cookie issued by instance A cannot be decrypted by instance B, and users get logged out or antiforgery tokens fail."

```csharp
builder.Services.AddDataProtection()
    .PersistKeysToStackExchangeRedis(redis, "DataProtection-Keys")
    .SetApplicationName("orders");

builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConn);
```

**Why it's true:**
- Replacement is normal: deploys, node failure, autoscaling. Design for it, not around it.
- Local disk inside a container is a writable layer that is deleted with the container.
- In-memory caches are fine as an optimisation, but never the source of truth.

**Trap:** *"Can't you use sticky sessions instead?"* → "It hides the problem. When that instance is replaced the state is gone anyway, and load spreads unevenly."

---

## 8. Rolling deployment with zero downtime. What happens to in-flight requests?

**Say it:**
"The orchestrator starts a new instance, waits for its readiness probe to pass, and only then sends it traffic. Then it takes an old instance out of rotation and sends it SIGTERM. A graceful app stops accepting new requests, finishes the in-flight ones, then exits. Kestrel and the generic host do this, bounded by `HostOptions.ShutdownTimeout`. Kubernetes must give it enough time with `terminationGracePeriodSeconds` larger than that. Two details people miss: removal from the load balancer and SIGTERM race each other, so I add a short `preStop` sleep, and the database change must be backward compatible, because old and new versions run side by side during the rollout."

```yaml
strategy:
  rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }   # never drop below desired capacity
```

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));
// terminationGracePeriodSeconds: 40, so the host finishes before SIGKILL
```

**Why it's true:**
- Without a readiness probe, traffic reaches a pod that is still warming up, so you get 502s.
- Without graceful shutdown, SIGKILL after the grace period cuts in-flight requests.
- Backward-compatible schema means expand, deploy, then contract: add the new column nullable, ship code that works with both, then remove the old column later.
- Long-running work should honour `CancellationToken` and `IHostApplicationLifetime.ApplicationStopping`.

**Trap:** *"A request takes 2 minutes. What happens on deploy?"* → "It gets cut unless the grace period is longer than the request. Better to move that work to a queue and make the handler idempotent so a retry is safe."

---

### Quick recall
Measure then scale cheap-to-expensive. Exit codes tell the story (137 OOM). SQL in containers: possible, rarely worth it. Multi-stage plus restore-layer cache. GC limit is 75% of container limit. Same image, external config. State goes out, including Data Protection keys. Rolling = readiness gate plus graceful drain plus compatible schema.

Next: Topic 2, Scaling, Load Balancer, Reverse Proxy.
