# 📡 How Microservices Communicate — Sync vs Async

> *Example: **Order Service** (OrdersDB) and **Payment Service** (PaymentsDB). Services communicate via **APIs instead of direct DB access**.*

---

## 1️⃣ Synchronous — request / response (REST, gRPC)

**Order Service calls Payment Service via HTTP and waits.**

```
Order MS ──HTTP──▶ Payment MS      (Order waits for the response)
```
| ✅ Pros | ❌ Cons |
|--------|---------|
| Simple, easy, well-known, no external dependency | **Tight coupling** / creates dependencies |
| Immediate response (good when you **need data now**) | If Payment is **slow or down → Order fails or hangs** |
| | **Long chain** (MS1→MS2→MS3) takes long; **error tracking is difficult** |
| | **API needs the service up, or it fails** |

### Protocols
| Option | Format | Notes |
|--------|--------|-------|
| **REST / SOAP** | text: XML / JSON / YAML | Easy and readable |
| **gRPC** | **binary** (more compact) | **Higher speed**; `.proto` file defines messages & services; client & server code **auto-generated** (contract-first); streaming support; changes are harder |
| **RPC** | Remote procedure invocation | |

### Making sync calls resilient 🛡️
- **Retry policy** + **Circuit Breaker** (e.g. via `IHttpClientFactory` + Polly) — after N failures, stop calling for a while.
- **Timeouts**, fallbacks.
- → [Resilience demo](../DotNet/README.md).

---

## 2️⃣ Asynchronous — messaging / event-driven

> **Order Service publishes `OrderPlaced` and moves on immediately without waiting.** Payment Service listens for the event and processes it async.
> **If Payment Service is down, the event stays in the queue and is processed later.**

```
Order MS ──msg──▶ [Message Broker: RabbitMQ / Kafka / Azure Service Bus] ──▶ Payment MS
```
| ✅ Pros | ❌ Cons |
|--------|---------|
| **Decoupled**, better for scalability & fault tolerance | **More complex** to implement |
| Sender doesn't wait; better performance & responsiveness | Harder to see "what's going on" → needs **good logging/observability** |
| Resilient: service down ⇒ message waits | No control over **message order / arrival** |
| One-to-many (events) | Eventual consistency |

> **When to use which:** **Sync (REST)** when you need an **immediate response** (fetch data). **Async (messages)** to **decouple** services where the sender doesn't need to wait.
> ⚠️ *Async/messaging is **not related to async/await** in C#.*

---

## 3️⃣ Messaging styles

### A) Point-to-point (Queue — one-to-one)
```
Shopping Basket MS ──▶ [Queue] ──▶ Order MS      (single receiver; message processed once)
```
- Sender doesn't wait; **message acts like a request for another service**.
- *Expects an action + full data included.*

### B) Publish / Subscribe (Topic — one-to-many)
```
Catalog MS ──▶ [Topic] ──┬──▶ Shopping Basket MS (own copy)
                         ├──▶ Order MS           (own copy)
                         └──▶ ...
```
- Many subscribers register to a **topic**; **each gets its own copy** (own mini-queue per subscription).
- Each subscriber **deletes only its own copy** after processing.
- Event = **small notification** (e.g. **price update**) — *"in catalog price updates, inform other MS → broadcast"*.
- **Flexible + scalable.**

### Request/response over messaging
- *Req/ack with callback*; **reply messages are neither a command nor an event.**
- `context.Reply(response)`.
- Fire-and-forget interactions: *call API and don't wait for response*.

### Tools
**RabbitMQ**, **Azure Service Bus** (cloud, async, dead-lettering, scalable), **Kafka**, **NServiceBus**, **MassTransit** ([NServiceBus](../NServiceBus/README.md) · [MassTransit](../MassTransit/README.md)).

---

## 4️⃣ Sync vs Async at a glance

| | **Sync** | **Async** |
|---|----------|-----------|
| Coupling | Tight (temporal + availability) | Loose |
| Caller waits? | ✅ | ❌ |
| Failure of callee | Caller fails | Message waits in queue |
| Pattern | Request/response | Command / event |
| Best for | Queries needing instant answer | Workflows, notifications, data propagation |

---

## 🧠 Quick recall
- Sync = simple but coupled; add **retry + circuit breaker**.
- Async = broker in the middle; **queue = 1→1, topic = 1→many**.
- Service A down? with messaging, **message waits**.
