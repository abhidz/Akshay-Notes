# 02. Scaling, Load Balancer, Reverse Proxy: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 2)
Notes: [3_Nginx-LoadBalancer-Proxy](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** your own notes and code that show the idea.

**What your repo really has (so you only claim what is true)**
- nginx with an `upstream`, 3 `ec-api` replicas in Compose, round robin, an `X-Upstream` header to see which replica answered. Verified in the note and in `nginx.conf`.
- YARP gateway with routes and clusters, one destination per cluster, plus a fixed-window rate limiter. No load-balancing policy or health check configured yet.
- Your note says health endpoints and nginx hardening (`least_conn`, `max_fails`) are **not applied yet**. So say "I know how to do it and I wrote it down", not "I run it in production".

---

## 1. 🔥 You scaled from 1 to 3 API instances and users now get randomly logged out. What went wrong?

**Say it:**
"Some piece of state lives inside one instance, and the load balancer sends the next request to a different instance. With sessions, the usual causes are three. In-memory session or in-memory cache, so instance B has never heard of the session on A. ASP.NET Data Protection keys: each instance generates its own keys, so a cookie that A encrypted, B cannot decrypt, and the user looks logged out. Or a JWT signed with a key that is generated at startup, so each instance signs with a different key. I confirm it by looking at which instance served each request, we add an `X-Upstream` style header for that. The fix is to externalise state: shared Data Protection keys in Redis or blob storage, sessions in Redis, and a fixed signing key from Key Vault. Sticky sessions would hide it, but I would not rely on them."

**Why it's true:**
- Symptom is random, not constant. Round robin sends a user to A, then B, then C, so one in three requests may succeed.
- Data Protection also breaks antiforgery tokens and `TempData`, so a user sees "antiforgery token invalid" on a form post. Same root cause.
- A stateless JWT API avoids most of this, but only if every instance validates with the same signing keys or the same JWKS endpoint.
- Quick proof in your Compose setup: `docker compose logs ec-api` shows the replica prefix per request.

```csharp
builder.Services.AddDataProtection()
    .SetApplicationName("ec-api")                                  // same name on every instance
    .PersistKeysToStackExchangeRedis(redisMux, "DataProtection-Keys");

builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConn); // for distributed session
builder.Services.AddSession();
```

**Trap:** *"Why not turn on sticky sessions and move on?"* → "It works until that instance is replaced or scaled in, then the state is gone anyway, and load gets uneven. It is a patch, not a fix."

**More:** [3_Nginx-LoadBalancer-Proxy.md, section 6 (stateless API) and 10 (production challenges)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) · same topic from the container side in [01_Docker-Containers.md, Q7](01_Docker-Containers.md) · [nginx.conf](../../../../CoreApplication/nginx.conf) · [docker-compose.yml (3 replicas)](../../../../CoreApplication/docker-compose.yml)

---

## 2. Round robin vs least connections vs IP hash: which one for a long-running request workload and why?

**Say it:**
"For long-running requests I pick least connections, or on an AWS ALB, least outstanding requests. Round robin assumes every request costs the same. If some requests take 30 seconds, round robin keeps handing new work to an instance that is already full, because it only counts turns, not load. Least connections sends the next request to the instance with the fewest active requests, so a busy one is skipped. IP hash gives stickiness, but many users sit behind one corporate NAT, so one instance gets a big share. I only use IP hash if I truly must keep a client on one node, and then I try to remove that need instead."

**Why it's true:**
- Round robin is fine when requests are short and similar. It is simple and has no state.
- Weighted variants help when instances are different sizes.
- Least connections needs the balancer to track active counts. Cheap, but with many balancer nodes each node only sees its own counts.
- Better still for very uneven cost: "power of two choices" (pick two at random, send to the less loaded). Many proxies use it to avoid herd behaviour.
- Long work should usually leave the request path anyway: return 202 and process through a queue.

```nginx
upstream api_backend {
    least_conn;
    server ec-api:8080 max_fails=3 fail_timeout=10s;
}
```

**Trap:** *"Least connections is always better, right?"* → "Not when a new instance joins cold. It has zero connections, so it gets flooded. I add slow start or warm-up weights."

**More:** [3_Nginx-LoadBalancer-Proxy.md, section 7 (algorithms)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) · [nginx.conf](../../../../CoreApplication/nginx.conf) (currently default round robin)

---

## 3. How does a load balancer decide an instance is unhealthy, and what is wrong with a health check that only returns 200 from `/health`?

**Say it:**
"There are two ways. Passive: the balancer watches real traffic, and after a number of failures or timeouts it marks the instance down for a while. That is nginx open source. Active: the balancer polls an endpoint on an interval, and after N failures in a row it removes the instance, and after M successes it adds it back. ALB, Kubernetes probes and HAProxy do this. A `/health` that always returns 200 only proves the process is running. The app can be up and still unable to reach the database, so the balancer keeps sending users to a broken instance. I split it: liveness is cheap and checks nothing external, readiness checks the critical dependencies. Failing liveness restarts the instance, failing readiness only removes it from traffic."

**Why it's true:**
- Do not put the DB in liveness. If SQL has an outage, every pod fails liveness, all restart together, and you add a restart storm to your outage.
- Keep readiness fast and cheap. A health check that runs a heavy query every 5 seconds from 3 balancer nodes becomes load itself.
- Beware the opposite failure: a readiness check that fails on a non-critical dependency (say a recommendations service) removes every instance at once. Check only what is truly required to serve traffic.
- Thresholds matter. Too sensitive and a GC pause flaps the instance. Too slow and users hit a dead node for 30 seconds. Check your platform defaults and tune (verify exact ALB defaults in the AWS docs).
- A shallow check can also lie in the other direction: thread pool starvation can make `/health` time out even though the DB is fine. That is a real signal, so keep a timeout on the check.

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<EcDbContext>(tags: new[] { "ready" });

app.MapHealthChecks("/health/live",  new HealthCheckOptions { Predicate = _ => false });
app.MapHealthChecks("/health/ready", new HealthCheckOptions { Predicate = c => c.Tags.Contains("ready") });
```

**Trap:** *"Your readiness checks the DB and the DB goes down. What do the instances do?"* → "They all go unready, the balancer returns 503 fast, and nothing restarts. That is correct. I would rather fail fast than serve errors, and I may add a degraded mode for reads from cache."

**More:** [3_Nginx-LoadBalancer-Proxy.md, section 8 (health checks)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md). Honest status: health endpoints are not yet implemented in the repo, the note says so. · [HTTP-Resilience notes](../../08_HTTP-Resilience/34_Circuit-Breaker.md) for the client-side version of the same idea.

---

## 4. Layer 4 vs layer 7 load balancing: when do you pick each?

**Say it:**
"Layer 4 balances TCP or UDP connections. It does not read the request, so it is very fast, keeps the client IP easily, and works for any protocol, such as gRPC over raw TCP, databases, or MQTT. Layer 7 reads HTTP, so it can route by path or host, terminate TLS, rewrite headers, do auth checks, rate limit, and retry. For a normal web API I pick L7, because I want path routing and TLS at the edge. I pick L4 when I need extreme throughput, non-HTTP protocols, static IPs, or TLS passthrough. A common setup is both: an L4 in front for static IPs and DDoS absorption, and L7 behind it for routing."

**Why it's true:**
- On AWS, NLB is L4, ALB is L7. ALB gives path and host rules, WebSocket support and per-request balancing.
- L4 balances per connection. With HTTP/2 and gRPC, one long-lived connection carries many requests, so an L4 balancer spreads connections evenly but the requests can be very uneven. L7 balances per request, which fixes this.
- L7 costs more CPU because it parses HTTP and holds TLS state.
- Your gateway (YARP) is an L7 reverse proxy written in .NET, so it can do per-route policy, which a pure L4 box cannot.

**Trap:** *"gRPC through an L4 balancer, any problem?"* → "Yes. One connection is pinned to one backend, so load is uneven. I use an L7 balancer that understands HTTP/2, or client-side balancing."

**More:** [3_Nginx-LoadBalancer-Proxy.md, sections 7 and 12](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) · [13_ApiGateway.md](../../04_APIs-And-Realtime/13_ApiGateway.md) · [YARP appsettings (routes/clusters)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/appsettings.json)

---

## 5. Where do you terminate TLS and why?

**Say it:**
"Normally at the edge: the load balancer or gateway holds the certificate, decrypts, and sends plain HTTP to instances inside a private network. The reasons are one place to renew and rotate certs, less CPU on the apps, and the L7 balancer can only route by path if it can read the request. The trade-off is that traffic inside the network is unencrypted. For regulated data or zero-trust setups, I re-encrypt to the backend, or use mTLS between services, often through a service mesh. I would not leave the internal hop open on a shared network. Also, when the proxy terminates TLS, the app must trust forwarded headers, or it thinks the request is HTTP and builds wrong redirect URLs."

**Why it's true:**
- Certificate management is the real operational pain. Managed certs on the ALB (ACM) renew automatically.
- Passthrough (L4) keeps end-to-end encryption but the balancer cannot see HTTP.
- Behind a proxy the app sees the proxy's IP and scheme. You must read `X-Forwarded-For` and `X-Forwarded-Proto`, and trust only known proxies, otherwise anyone can spoof their IP.
- Your nginx already sets `X-Real-IP` and `X-Forwarded-For`, but the .NET side needs middleware to use them.

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownNetworks.Clear(); o.KnownProxies.Clear();   // in prod: add the proxy network, do not trust everyone
});
app.UseForwardedHeaders();   // before auth, HTTPS redirection, rate limiting by IP
```

**Trap:** *"Your rate limiter keys by IP and all users are blocked at once."* → "The app sees the proxy IP for everyone. I forward the client IP, trust the proxy, and key on the real address."

**More:** [3_Nginx-LoadBalancer-Proxy.md, section 12 (TLS on ALB)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) · [14_RateLimiting.md](../../04_APIs-And-Realtime/14_RateLimiting.md) · [gateway Program.cs (fixed-per-ip limiter)](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) · [nginx.conf (forwarded headers)](../../../../CoreApplication/nginx.conf)

---

## 6. The load balancer itself is a single point of failure. How do you remove that?

**Say it:**
"By running more than one and making the entry point redundant. In the cloud I use a managed balancer like ALB, which already runs across several availability zones and several nodes behind one DNS name, so I do not run it myself. If I run my own nginx or HAProxy, I run at least two, in different zones, and share one address with keepalived and a virtual IP, or put them behind DNS or an anycast or L4 layer. Then I test it by killing one balancer node and watching traffic. The part people miss is that redundancy must also include the layer above it, such as DNS, and health checks must be good enough to take a dead node out of rotation quickly."

**Why it's true:**
- Active-passive (VIP moves on failure, simple) vs active-active (both serve, needs DNS or an upstream L4).
- DNS has TTL. If you rely on DNS failover, clients may keep the old IP for the TTL. Keep TTL low for the entry record.
- A managed balancer is not magic: it has limits and needs pre-warming for sudden spikes (verify with the provider for very large bursts).
- Your Compose demo has one nginx container. That is a single point of failure, fine for learning, not for production. Say that out loud.

**Trap:** *"Now you have two balancers. How does the client know which to use?"* → "One shared virtual IP, or one DNS name with several records plus health checks. The client sees one address."

**More:** [3_Nginx-LoadBalancer-Proxy.md, section 10 (LB single point of failure) and 11 (self-managed vs ALB)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) · [docker-compose.yml (one nginx today)](../../../../CoreApplication/docker-compose.yml)

---

## 7. 🧠 A slow instance is not down, only slow. What does your load balancer do and what should it do?

**Say it:**
"By default it does nothing useful, and that is the dangerous part. The health check still passes, so the balancer keeps sending a full share of traffic to the slow node. Round robin makes it worse: that node's requests pile up, its thread pool or connection pool fills, and users see timeouts on one third of requests. What it should do: use least connections or least outstanding requests, so a slow instance naturally gets less work. Add outlier detection, so an instance with high latency or error rate is ejected for a while. Set timeouts, and a retry on a different instance for idempotent calls only. And make the health check measure real readiness, not just 'process is alive'. On my side I also want a circuit breaker and a timeout on every outgoing call, so one slow dependency does not make the whole instance slow."

**Why it's true:**
- This is "gray failure": partially broken, passes simple checks. It causes more real outages than clean crashes.
- Why is one instance slow? Noisy neighbour, GC pressure, a bad deploy, a cold cache, a stuck connection pool. Compare p99 per instance, not only the average. Averages hide it.
- Retry must go to a different instance and only for safe or idempotent requests, with a budget, or retries multiply load.
- Eject and then probe again slowly (slow start), so the instance can recover.
- nginx has `proxy_next_upstream` and `proxy_read_timeout`. ALB has least outstanding requests and slow start. Envoy and YARP-style proxies support passive health policies (verify exact YARP options in the docs for your version).

```nginx
location / {
    proxy_pass http://api_backend;
    proxy_connect_timeout 1s;
    proxy_read_timeout    5s;
    proxy_next_upstream   error timeout http_502 http_503;   # idempotent GETs only in practice
    proxy_next_upstream_tries 2;
}
```

**Trap:** *"The balancer retries on timeout. Is that safe?"* → "Only for idempotent requests. For a POST it can create a duplicate, so I use an idempotency key with a unique constraint."

**More:** [3_Nginx-LoadBalancer-Proxy.md, section 10 (uneven load, cascade, retry duplicates)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) · [30_Timeouts.md](../../08_HTTP-Resilience/30_Timeouts.md) · [34_Circuit-Breaker.md](../../08_HTTP-Resilience/34_Circuit-Breaker.md) · [35_Bulkhead-Isolation.md](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md) · [Resilience POC Program.cs (timeout, retry, breaker, bulkhead)](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs)

---

## 8. Vertical vs horizontal scaling for a stateful service (a SQL database or a cache). What changes?

**Say it:**
"For stateless services horizontal is easy: add copies. For stateful ones, the state has to be split or copied, and that is the hard part. For a SQL database I scale up first, because it is simple and keeps transactions on one node, and I add read replicas for reads. Writes cannot scale by adding replicas, so past the limit of one big primary I need partitioning or sharding, and that changes the app: cross-shard queries, no easy joins, no single-transaction guarantees. For a cache like Redis, horizontal means Redis Cluster, which splits keys across nodes by hash slot, plus replicas for failover. That scales memory and throughput, but multi-key operations must stay in one slot, and one hot key still sits on one node. So the rule is: stateless goes out, stateful goes up until it hurts, then I choose between replicas, partitioning, or sharding based on whether reads or writes are the limit."

**Why it's true:**
- Vertical ceiling: biggest machine, and it is still one failure domain. Upgrades often need a restart.
- Replicas: scale reads, add failover, not writes. See topic 3.
- Sharding adds routing, rebalancing, resharding pain, hot shards, and cross-shard transactions.
- Redis Cluster: 16,384 slots, key to node by `CRC16(key) % 16384`. Use hash tags `{user:42}` to keep related keys together.
- Cheap steps before sharding: indexes, caching, archiving old data, partitioned tables on one server.

**Trap:** *"Just add more SQL Server nodes behind the load balancer?"* → "Not as simple as with APIs. They would have separate data. I need replication, or a sharded design, not a plain load balancer."

**More:** [4_Database-Replication.md](../../02_Database/4_Database-Replication.md) · [15_Database-Partitioning.md](../../02_Database/15_Database-Partitioning.md) · [16_Database-Sharding.md](../../02_Database/16_Database-Sharding.md) · [10_Redis-Eviction-HotKey-BigKey.md, section 2 (key to node mapping)](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) · [3_Nginx-LoadBalancer-Proxy.md, section 11 (API scale moves bottleneck to DB)](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md)

---

### Quick recall
Random logout after scale-out = state inside one instance (sessions, Data Protection keys, signing keys). Long requests: least connections. Health: liveness cheap, readiness checks real dependencies, never DB in liveness. L4 fast and protocol-agnostic, L7 routes and terminates TLS. TLS at the edge, trust forwarded headers only from known proxies. LB redundancy: managed multi-AZ or two nodes with a shared VIP. Slow is worse than down: least connections, outlier ejection, timeouts, safe retries. Stateful: up first, then replicas, then shard.

Next: Topic 3, Database Replication.
