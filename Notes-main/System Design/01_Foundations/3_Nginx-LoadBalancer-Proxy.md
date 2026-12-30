# Load Balancer, nginx, Reverse Proxy, Forward Proxy

Short notes. Continuation of [2_Docker-Deep-Dive.md](2_Docker-Deep-Dive.md).

Implemented in this repo:

| What | File |
|---|---|
| nginx config (upstream + proxy_pass) | [CoreApplication/nginx.conf](../../../CoreApplication/nginx.conf) |
| 3 API replicas + nginx service | [CoreApplication/docker-compose.yml](../../../CoreApplication/docker-compose.yml) |

---

## 1. Proxy types

| | Forward proxy | Reverse proxy |
|---|---|---|
| Sits in front of | **Clients** | **Servers** |
| Hides | the client from the internet | the servers from the client |
| Who configures it | client side (e.g. company network) | server side |
| Example | corporate proxy for employees | nginx in front of APIs |

```text
Forward:  Client → [ Proxy ] → Internet
Reverse:  Client → [ Proxy ] → Backend servers (hidden)
```

The client thinks it talks to one server. The reverse proxy forwards the request to a backend and returns the response.

---

## 2. Load balancer vs nginx

| Term | What it is |
|---|---|
| Load balancer | A **role**: one entry point that spreads requests across N instances |
| Reverse proxy | The **mechanism**: forward requests on behalf of the backend |
| nginx | A **tool** that can act as a reverse proxy and load balancer |
| Other tools | HAProxy, Traefik, YARP (.NET), **AWS ALB** (managed) |

**A load balancer is a reverse proxy that picks among several backends.**

---

## 3. Why a load balancer

- **One fixed address** for users, no per-instance ports.
- **Spreads load** across instances (round robin by default).
- **Health checks**: stops sending traffic to a dead instance.
- **Add/remove instances** without users noticing.
- Hides internal servers (security).

Algorithms: round robin (default), least connections, IP hash (same client to same instance).

---

## 4. nginx config (3 API instances, 1 DB)

Source: [CoreApplication/nginx.conf](../../../CoreApplication/nginx.conf)

```nginx
events {}

http {
    upstream api_backend {
        server ec-api:8080;          # service name : internal container port
    }

    server {
        listen 80;

        location / {
            proxy_pass http://api_backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

| Directive | Meaning |
|---|---|
| `upstream` | List of backends |
| `server ec-api:8080` | Service name + the port the API listens on **inside** the container |
| `listen 80` | Port nginx listens on inside its container |
| `proxy_pass` | Forward the request to the upstream |

```text
Client → localhost:8080 → nginx:80 → ec-api:8080 (one of 3) → sqlserver:1433
```

- **The DB is not behind nginx.** Each API container connects to `sqlserver` directly. One DB instance means nothing to balance.
- **One name covers all instances.** Compose DNS resolves `ec-api` to all 3 container IPs. No `ec-api1/2/3` lines needed.
- nginx resolves the name **once at startup**; restart nginx after scaling.

---

## 4b. Compose changes for 3 replicas

Source: [CoreApplication/docker-compose.yml](../../../CoreApplication/docker-compose.yml)

```yaml
ec-api:
  image: ecapi:compose
  build: { context: ., dockerfile: EC.Api/EC.Api/Dockerfile }
  deploy:
    replicas: 3            # number of instances
  # no container_name (would block replicas)
  # no ports (only nginx is published)

nginx:
  image: nginx:stable
  container_name: nginx
  depends_on: [ec-api]
  ports: ["8080:80"]       # host 8080 -> nginx 80
  volumes:
    - ./nginx.conf:/etc/nginx/nginx.conf:ro
```

Run and inspect:

```powershell
docker compose up -d --build --remove-orphans
docker compose ps                 # 3 ec-api containers + nginx + sqlserver + rabbitmq
docker compose logs ec-api        # prefix shows which replica handled the request
```

`nginx.conf` adds a response header `X-Upstream` with the IP of the replica that served the request.

Verified result (6 requests to `http://localhost:8080/swagger/index.html`): all `200`, round robin across 3 replicas:

```text
172.18.0.6:8080 -> 172.18.0.4:8080 -> 172.18.0.5:8080 -> 172.18.0.6:8080 -> 172.18.0.4:8080 -> 172.18.0.5:8080
```

---

## 5. Where the instance count lives

| Local | AWS |
|---|---|
| `deploy.replicas: 3` / `--scale ec-api=3` | ECS `desiredCount` / EKS `replicas` / auto scaling |
| nginx | **ALB** (dynamic targets, health checks) |
| `nginx.conf` upstream | ALB target group |

The instance count is platform config, not application code. Same image, different number of copies.

---

## 6. Prerequisite: stateless API

Behind a load balancer, consecutive requests can hit **different instances**. The API must keep no state in its own memory.

| State | Where it should live |
|---|---|
| Business data | Database |
| Auth/session | JWT |
| Cache | Redis |
| Files | S3 / object storage |

---

## 7. Algorithms

| Algorithm | Behaviour | Use when |
|---|---|---|
| Round robin (default) | Next server in turn | Similar requests, similar servers |
| Weighted | More traffic to bigger servers | Mixed server sizes |
| Least connections (`least_conn`) | Server with fewest active requests | Uneven request cost, long requests |
| IP hash | Same client IP to same server | Sticky behaviour (avoid; prefer stateless) |

L4 (NLB) forwards TCP, fast, no content awareness. L7 (ALB, nginx http) understands HTTP: path/host routing, TLS termination.

---

## 8. Health checks

| Type | How | Tools |
|---|---|---|
| Passive | Reacts to real request failures (`max_fails`, `fail_timeout`) | nginx OSS (only option) |
| Active | LB polls an endpoint every N seconds | ALB, K8s probes, nginx Plus, HAProxy |

Two endpoints:

| Endpoint | Question | Checks | On failure |
|---|---|---|---|
| `/health/live` | Is the process alive? | Nothing external | Restart the instance |
| `/health/ready` | Can it serve traffic now? | DB (and critical deps) | Stop routing, do **not** restart |

Do not check the DB in liveness: restarting the API does not fix a DB outage and causes restart loops.

.NET: `AddHealthChecks().AddDbContextCheck<EcDbContext>(tags: ["ready"])`, then `MapHealthChecks("/health/live", Predicate = _ => false)` and `MapHealthChecks("/health/ready", Predicate = c => c.Tags.Contains("ready"))`. They are middleware, not controllers. The app only exposes them; the caller is configured separately:

| Platform | Where configured |
|---|---|
| Docker Compose | `healthcheck:` on the service (marks container healthy/unhealthy only; does not reroute traffic) |
| Kubernetes | `readinessProbe` / `livenessProbe` in the Deployment |
| AWS ALB | Target group health check path `/health/ready` |
| ECS | Task definition `healthCheck` + ALB target group |
| nginx OSS | Cannot poll; passive only |

Status in repo: health endpoints are **not implemented yet**; nginx hardening (`least_conn`, `max_fails`, timeouts) is **not applied yet**.

---

## 9. Compose vs Kubernetes vs ECS

One per environment, not together.

| Environment | Tool |
|---|---|
| Local / dev / CI | Docker Compose |
| Production | Kubernetes (EKS) or ECS, with ALB in front |

Same image everywhere; only the platform config (replicas, probes, LB) changes.

---

## 10. Production challenges

| Problem | Fix |
|---|---|
| Sticky sessions (state on one server, uneven load) | Stateless services: JWT, Redis |
| Retry creates duplicates (POST timed out but succeeded) | Idempotency key + **unique constraint** in DB (atomic across instances). Check-then-insert alone races. |
| Deploy drops in-flight requests | Connection draining (ALB deregistration delay), graceful shutdown |
| LB is a single point of failure | Multiple LB nodes across AZs (ALB is managed multi-AZ) |
| Uneven load | `least_conn`, weights |
| One failure overloads the rest (cascade) | Autoscaling, rate limits, circuit breakers, timeouts |
| Slow shared dependency (DB) | LB cannot help; scale/replicate the DB |

Note: the Outbox pattern guarantees "DB change + event publish" atomically; it does not prevent duplicate requests. The Inbox / idempotent consumer does.

---

## 11. Trade-offs

| Decision | Gain | Cost |
|---|---|---|
| Add LB | Availability, scale, zero-downtime deploys | Extra hop, extra component to keep alive |
| Active vs passive checks | Active detects failure before users do | Extra traffic, bad check can remove healthy nodes |
| Self-managed (nginx) vs ALB | nginx: cheap, control. ALB: no ops, multi-AZ | nginx: you run HA. ALB: cost, less control |
| More API replicas | Throughput, availability | More DB connections; DB becomes the bottleneck |

Scaling the API without scaling the DB only moves the bottleneck. Next topic: Database Replication.

---

## 12. AWS mapping

| Local | AWS |
|---|---|
| nginx | ALB (L7) / NLB (L4) |
| `upstream` | Target group |
| replicas | ECS `desiredCount` / EKS replicas / auto scaling |
| passive checks | Target group active health checks (`/health/ready`) |
| TLS on proxy | ACM certificate on ALB listener |
| nginx single container | ALB across multiple AZs |

TLS terminates at the LB; the API listens on plain HTTP internally.

---

## Crux

1. **Forward proxy hides clients; reverse proxy hides servers.**
2. **Load balancer = reverse proxy that chooses among several backends.**
3. **nginx is a tool;** ALB is the AWS equivalent.
4. **Only the load balancer publishes a port.** API instances stay internal.
5. **One service name = all instances** (Compose DNS). The instance count is set in compose / the platform, not in `nginx.conf`.
6. **The DB is not load balanced here;** it is a single stateful instance.
7. **The API must be stateless** for any of this to work.
8. **Health checks:** liveness restarts, readiness removes from traffic; the app exposes endpoints, the platform is configured to call them.
9. **Retries need idempotency;** the DB unique constraint is the real guard.
10. **The LB moves the bottleneck to the DB,** which leads to replication.
