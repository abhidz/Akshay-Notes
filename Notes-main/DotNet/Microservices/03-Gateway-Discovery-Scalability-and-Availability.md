# 🚪 API Gateway, Service Discovery, Scalability & Availability

## 1️⃣ API Gateway — single entry point

> A **single gateway to access all MS** (User + Order + Product) — **unified interface**, the "front door".

### Why
- Client would otherwise need to know every service's address ("front-end knows about services — what they are / return types").
- Adds **different clients & gateways** (e.g. BFF per client).
- **Aggregation** — combine results of 2+ services into one response.

### Responsibilities
| | |
|---|---|
| **Routing / proxy** | Deviate/invoke call to the right service via proxy |
| **Authentication & authorization** | Delegated to one service — **Identity & Access Management**; access-token exchange between services (or cookies) |
| **Login / logout** | |
| **Rate limiting / throttling** | Control API usage, API call limit within a period, **defend against DoS** |
| **3rd-party access** | Control who can use the API |
| **Auditing** | Record user behaviour (visited pages, browsed products, user activity) |
| **Monitoring** | Health checks, **statistics** — which service has heavy load |
| **CORS** | Services interacting cross-origin need extra HTTP headers to permit different ORIGIN ([CORS](../DotNet/07-CORS.md)) |
| **Load balancing** | Choose instance by algorithm |

> Tools: **Ocelot, YARP, Azure API Management**.

---

## 2️⃣ Service Registry & Discovery 📒

**Problem:** network addresses are **dynamic** — they change frequently for each sub-domain service (new instances, restarts).
**Solution:** **Service Registry** — like a **phone book** (logical name ↔ address). Services **register themselves**; clients/gateway **discover** them. With **multiple instances of the same service** (e.g. Product), all instances are in the registry.
→ **Load balancer** chooses an instance by algorithm: **round robin**, **weighted capacity**.
*Examples:* Consul, Eureka, Kubernetes DNS.

---

## 3️⃣ Availability & Scalability

| | Meaning |
|---|---------|
| **Availability** | Operational at a given time |
| **Scalability** | Ability to handle more load |

### 💥 Single Point Of Failure (SPOF)
If a service goes down → callers fail → **eventually the whole app can go down** (Order calls Purchase service which is down).
**All SPOFs should be scaled horizontally.**

### Scaling options
| | **Scale UP (vertical)** | **Scale OUT (horizontal)** |
|---|------------------------|----------------------------|
| How | **Add more power** to existing machine (CPU, RAM) | **Add more machines/instances** |
| Pros | Simple | No upper limit, higher availability |
| Cons | **Disadvantages:** limits, downtime, SPOF | Needs load balancer + stateless services |
| Example | | *Product MS replicated onto different machines*; **Christmas arrives → heavy load** → add instances |

### Protect services from failure
- **Circuit breaker** — "after some count it will stop calling the API"
- **Health checks**
- **Retry + timeout + fallback**
- **Load balancer** across instances
- **Message queues** to absorb spikes

---

## 🧠 Quick recall
- **Gateway** = one entry + auth + rate limit + aggregation.
- **Registry** = phone book; **load balancer** = round robin / weighted.
- **Scale out** (horizontal) > scale up; kill SPOFs.
