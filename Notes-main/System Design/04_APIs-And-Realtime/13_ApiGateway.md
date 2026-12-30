# 13. API Gateway (YARP)

Status: Implemented and verified — `EC.ApiGateway` (YARP reverse proxy) in front of `ec-api` (3 replicas) and `sales-api` (1 replica), path-based routing (`/case`, `/sales`), confirmed with curl through the gateway and directly against each backend.

---

## 1. Real Production Problem

With multiple backend services (`ec-api`, `sales-api`, and growing), clients would otherwise need to know:

- Every service's own host/port (`ec-api:8080`, `sales-api:8080`, ...).
- Which service owns which URL path.
- How to handle a service having multiple replicas (load balancing across them).

That means every client (web app, mobile app, Postman, another service) hard-codes internal network details that change as services move, scale, or get added/removed. There's also no single place to add cross-cutting concerns (auth, rate limiting, TLS termination, logging) without repeating it in every service.

## 2. Why Existing Design Fails

- **No single entry point:** clients call N different hosts/ports directly — brittle, and every service must be reachable from outside the internal network.
- **Replica awareness leaks to the client:** with `ec-api` running 3 replicas, "which instance do I call?" becomes the client's problem instead of being handled centrally.
- **Cross-cutting concerns duplicated:** auth, rate limiting, request logging would need to be implemented identically in every backend service instead of once.
- **Internal refactors become breaking changes:** renaming a service or moving a route means updating every client, instead of one routing config.

---

## 3. Architecture

```mermaid
flowchart LR
    Client -->|:8080| GW[EC.ApiGateway - YARP]
    GW -->|"/case/*"| API1[ec-api replica 1]
    GW -->|"/case/*"| API2[ec-api replica 2]
    GW -->|"/case/*"| API3[ec-api replica 3]
    GW -->|"/sales/*"| SALES[sales-api]
```

- Client only ever talks to the gateway on one host:port (`localhost:8080`).
- Gateway matches the request path against configured routes, forwards to the matching cluster's destination(s).
- Docker's internal DNS (`http://ec-api:8080`) resolves to whichever replica is available — YARP + Docker networking handle the fan-out, the client never sees replica count.

---

## 4. Practical Implementation (this repo)

- Added `sales-api` as a second minimal backend purely to prove multi-service routing works (not a real business service).
- `appsettings.json` in `EC.ApiGateway` defines two routes, each mapped to exactly one cluster:

```json
"Routes": {
  "sales-route": { "ClusterId": "sales-api-cluster", "Match": { "Path": "/sales/{**catch-all}" } },
  "case-route":  { "ClusterId": "ec-api-cluster",     "Match": { "Path": "/case/{**catch-all}" } }
},
"Clusters": {
  "ec-api-cluster":    { "Destinations": { "destination1": { "Address": "http://ec-api:8080" } } },
  "sales-api-cluster": { "Destinations": { "destination1": { "Address": "http://sales-api:8080" } } }
}
```

- One literal path prefix → one cluster. There is no "default"/catch-all route left — anything outside `/case/*` or `/sales/*` 404s at the gateway, before ever reaching a backend.
- Verified with curl: `/sales/ping` → 200, `/Case` → 200 (`[Route("[controller]")]` + case-insensitive path match), `/Customer` and `/swagger/*` → 404 (no route defined for them).
- Swagger: tried adding a gateway route straight to `ec-api`'s `/swagger`, then removed it again — decided direct, dev-only host ports (`ec-api: 8091-8093`, `sales-api: 8082` in `docker-compose.yml`) are simpler for local Swagger access and keep the gateway itself free of debug-only routes.

### Try it yourself

| URL (through the gateway) | Hits | Code |
|---|---|---|
| `http://localhost:8080/Case/` | `ec-api`, `CaseController` | [CaseController.cs](../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs) |
| `http://localhost:8080/sales/ping` | `sales-api`, minimal API | [Program.cs](../../../SalesService/EC.SalesService/EC.SalesService/Program.cs) |

Route definitions: [appsettings.json](../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/appsettings.json) (`ReverseProxy` section).

Dev-only direct access (bypassing the gateway, Swagger etc.): `http://localhost:8091/swagger/index.html` (any of `8091`/`8092`/`8093` for `ec-api` replicas), `http://localhost:8082/swagger/index.html` for `sales-api` — see `ports:` under `ec-api`/`sales-api` in [docker-compose.yml](../../../CoreApplication/docker-compose.yml).

---

## 5. .NET Code Mapping

| Piece | Role |
|---|---|
| `Yarp.ReverseProxy` NuGet package | Reverse proxy engine |
| `appsettings.json` → `ReverseProxy` section | Declarative routes + clusters (no proxy code needed) |
| `Program.cs` → `AddReverseProxy().LoadFromConfig(...)`, `MapReverseProxy()` | Wires config into the ASP.NET pipeline |
| `docker-compose.yml` → `gateway` service | Only service that publishes a host port (`8080:8080`); backends publish none in the "production-like" state |
| `ec-api`'s own `[Route("[controller]")]` | Decides the literal path (`/Case`, `/Customer`) that the gateway's route pattern must match |

---

## 6. Trade-offs

| Gain | Cost |
|---|---|
| One entry point, internal topology hidden from clients | Gateway is a new single point of failure / extra hop (mitigate: run it replicated too) |
| Central place for routing, and later auth/rate limiting | Extra config to maintain (routes + clusters) as services are added |
| Replica count is invisible to clients | One literal path can only map to one cluster — can't split a single path across two backends |

---

## 7. How AWS Provides This

| Local | AWS |
|---|---|
| YARP reverse proxy, config-driven routes | API Gateway (REST/HTTP API) or Application Load Balancer with path-based routing rules |
| Docker internal DNS to reach replicas | ALB target groups / ECS service discovery |
| Manual route config in `appsettings.json` | API Gateway resource/method mappings, or ALB listener rules |

---

## 8. Crux

- Gateway = single entry point; clients never know how many replicas or which internal service owns a path.
- YARP routes are literal path-prefix → single cluster; no route = 404 at the gateway, request never reaches a backend.
- Direct per-service ports (`8091-8093`, `8082`) are a local dev/debug convenience only — not how real deployments expose services; production relies on the gateway (or `kubectl port-forward` for ad-hoc K8s debugging) instead.
