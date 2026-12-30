# 🛟 Failure Handling & Distributed Transactions (Interview Answer)

> **Failures are inevitable in a distributed system.** Handling them is "not rocket science" — it's **normal C# code + the right patterns** (retries, idempotency, saga, DLQ).

## 1️⃣ The 4-part story

| Part | Idea |
|------|------|
| **1. Microservices communication** | Independent, loosely coupled services communicate **sync (REST)** or **async (messages)** |
| **2. NServiceBus / MassTransit** | Messaging framework — **commands** (actions to perform) & **events** (notifications of something that happened); resilience & separation of concerns |
| **3. Saga pattern** | Manages **distributed transactions** across services by coordinating **local transactions** and handling **rollbacks** |
| **4. Saga orchestration** | Central saga drives the flow; compensates on failure |

- **Sync (REST):** when you need an **immediate response** (fetch data).
- **Async (message):** to **decouple** — service sends command/event and **doesn't wait**.
- **Resilience:** if a service is down, **messages are not lost** — processed when it's back.

---

## 2️⃣ ✅ Failure-handling strategy — how to answer

1. **Transient failures** (network blip) → **Retry** (immediate, then delayed).
2. **Persistent failures** → move message to **Dead Letter / Error queue** for manual inspection & debugging.
3. **Compensation / rollback logic** — *rollback isn't automatic; you write it explicitly.*
   - Payment fails → payment service publishes **`PaymentFailed`** (or sends a command) → you write the **handler that undoes previous actions** (e.g. **release reserved stock**).
4. **Idempotent handlers** — messages can be delivered **more than once**; handling the same event twice mustn't cause side effects.
5. **Observability** — logging, monitoring, alerts to detect & fix failures quickly.
6. **Circuit breaker / timeouts** for sync calls.

### Compensation example (e-commerce)
```
Order Created ✅ → Stock Reserved ✅ → Payment ❌ Failed
   └─ PaymentFailed → Saga → ReleaseStock (compensate) → CancelOrder
```

### Interview tips
- **Practicality:** use real-world examples (e-commerce, payments).
- **Simplicity:** explain concepts straightforwardly.
- **Confidence:** it's just good coding practices + understanding distributed systems.
- Interviewers want to see you understand: **failure is normal, compensation, idempotency, eventual consistency, retries + DLQ**.

---

## 3️⃣ Distributed transaction — why no 2PC?

- Order, Payment, Inventory, Shipping have **separate DBs** → can't use one ACID transaction.
- Use **Saga**: a sequence of **local transactions**, each service commits its own, with **compensating actions** on failure → **eventual consistency**.
→ See [NServiceBus Saga](../NServiceBus/03-Sagas.md) · [MassTransit Saga](../MassTransit/05-Saga.md).

---

## 🧠 Quick recall
> **Retry → DLQ → Compensate (saga) → Idempotent → Observe.**
