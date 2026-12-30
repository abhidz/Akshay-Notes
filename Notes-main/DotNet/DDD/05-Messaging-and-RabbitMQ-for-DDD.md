# 🐇 Messaging & RabbitMQ (why DDD needs a message broker)

## 1️⃣ Problem without a message broker

If **Service A calls Service B directly** (HTTP):
- **B is down → A fails**
- **Traffic spike → B overloads**
- **Tight coupling** between services

> **RabbitMQ** = a **message broker** between services → reliable **asynchronous** communication in distributed systems.

### Benefits
| Benefit | Meaning |
|---------|---------|
| **Decoupling** | Sender and receiver **needn't be online at the same time**; messages wait in the queue |
| **Async processing** | User request finishes fast; heavy work runs in background |
| **Load leveling** | Queue absorbs spikes; consumers process at controlled speed |
| **Scalability** | Add more consumers to process in parallel |
| **Reliability** | Messages survive failures (ack / persistence) |

**Real case:** API receives order → puts `OrderPlaced` in RabbitMQ → Inventory / Email / Billing consume separately. **One message triggers multiple services.**

---

## 2️⃣ Core model

```
Producer ──▶ Exchange ──(Binding + Routing key)──▶ Queue ──▶ Consumer
```
| Concept | Role |
|---------|------|
| **Producer** | Sends to an **exchange** (knows exchange name + routing key) |
| **Exchange** | **Router** of messages |
| **Queue** | **Actual storage** of messages; consumer reads from it (knows queue name) |
| **Binding** | Connects exchange → queue. **Without binding, exchange can't send to queue.** |
| **Routing key** | **Address label** on the message (e.g. `order.created`) |
| **Connection** | TCP connection from app → RabbitMQ (expensive; **create once, reuse**) |
| **Channel** | **Virtual connection inside a connection** — "Connection = building, Channels = rooms"; most operations happen via channels |

> **Why both Exchange and Queue?** Routing rules can change **without changing producer logic**.

### Exchange types
| Type | Routing | Use |
|------|---------|-----|
| **Direct** | **Exact** routing-key match | Specific queue by fixed key; clear command channels |
| **Fanout** | **Ignores key** → sends to **all** bound queues | Broadcast (e.g. `ProductPriceChanged` → cache, search indexer, analytics) |
| **Topic** ⭐ | **Pattern** matching: `*` one word, `#` many words | **Most flexible; best default for events** |

Binding examples (topic): `order.*` → all single-word order events · `#.failed` → all failure events · keys: `order.created`, `order.cancelled`, `payment.failed`.

---

## 3️⃣ Reliability

### Acknowledgements (ack)
| Mode | Behavior |
|------|----------|
| **Auto-ack** ❌ risky | Message considered done **immediately** — lost if consumer crashes |
| **Manual ack** ✅ | Consumer receives → processes → **ack on success** / **nack/reject on failure** (optionally requeue) |

- If no ack and consumer **dies**, RabbitMQ **redelivers**.
- Payment processing: **ack only after DB update succeeds**. Email: **nack + retry** on transient SMTP failure.

### Durability & persistence — all three needed to survive a broker restart
- **Durable exchange** · **Durable queue** · **Persistent message** (written to disk).

### Retry & DLQ
| Strategy | Meaning |
|----------|---------|
| **Immediate retry** | Quick retries in consumer |
| **Delayed retry** | Wait before retry — better for **transient outages** (DB down, timeout) |
| **DLQ (Dead Letter Queue)** | After retry limit → move to DLQ instead of retrying **forever**; **prevents queue blockage**; keeps bad messages for **inspection/replay** |

### Patterns worth knowing
- **Transactional Outbox** · **Inbox / Idempotent consumer** → [MassTransit reliability](../MassTransit/04-Reliability-Retry-DLQ-Outbox-Inbox.md)
- Events example: `CustomerUpdated`, published through **RabbitMQ / NServiceBus / Kafka**.

---

## 🧠 Quick recall
- Producer → **Exchange** → (binding) → **Queue** → Consumer.
- **Topic** exchange = default for events; **fanout** = broadcast; **direct** = exact.
- **Manual ack + durable + persistent + retry + DLQ** = reliable.
- See also [MassTransit](../MassTransit/README.md) and [NServiceBus](../NServiceBus/README.md).
