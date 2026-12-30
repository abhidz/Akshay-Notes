# 🎭 Saga — Managing Multi-Step Business Workflows ⭐

> *"Most important advanced topic"*
> A **Saga** is a **stateful coordinator** that manages a **long-running workflow across multiple microservices** and uses **compensation actions** to handle failures.

---

## 1️⃣ The problem

**Order process = a journey:**
```
Order Created → Reserve Inventory → Take Payment → Create Shipment
```
❓ **Can we do all of this in one transaction? NO.**
Inventory, Payment and Shipping are **different services with different databases** → no single DB/ACID transaction (and no distributed transaction in practice).

### Without Saga
```
Order Created ✅ → Inventory Reserved ✅ → Payment Failed ❌
Now what? Inventory is still reserved… manual cleanup needed.
```

### With Saga ✅
> A Saga manages a **long-running business workflow across multiple services**.
> When payment fails, the saga can **Undo** earlier steps — this is called **Compensation** (a *compensating transaction*).

```
Payment Failed → Saga → Release Inventory (compensate) → Cancel Order
```

---

## 2️⃣ Key concepts

| Term | Meaning |
|------|---------|
| **Saga / distributed-transaction pattern** | Sequence of local transactions coordinated by messages |
| **Saga = Coordinator / Manager** | Holds the **state** of one order's journey |
| **Compensating transaction** | An **undo** action for a completed step (release inventory, refund payment) |
| **CorrelationId** | Unique id tying all messages of **one workflow instance** together (e.g. `OrderId`) — **Saga Correlation** |
| **Eventual consistency** | System becomes consistent **over time**, not instantly |
| **At-least-once delivery** | Messages may repeat → handlers must be **idempotent** ([reliability](04-Reliability-Retry-DLQ-Outbox-Inbox.md)) |

---

## 3️⃣ Two styles

| | **Choreography-based Saga** | **Orchestration Saga** ⭐ |
|---|----------------------------|---------------------------|
| Control | **No central brain** — services react to each other's **events** | **Central coordinator** (saga state machine) tells services what to do |
| Coupling | Services know about each other's events | Services only talk to the orchestrator |
| Visibility | Hard to see the whole flow | **Whole workflow in one place** |
| Best for | Simple, few steps | **Complex** multi-step flows |
| MassTransit | Events + consumers | **Saga State Machine (Automatonymous)** |

---

## 4️⃣ MassTransit state machine (orchestration) — sketch

```csharp
public class OrderState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }          // = OrderId
    public string CurrentState { get; set; }
}

public class OrderStateMachine : MassTransitStateMachine<OrderState>
{
    public State InventoryReserved { get; private set; }
    public State Completed         { get; private set; }

    public Event<OrderCreated>     OrderCreated     { get; private set; }
    public Event<InventoryReservedEvent> InventoryOk { get; private set; }
    public Event<PaymentFailed>    PaymentFailed    { get; private set; }

    public OrderStateMachine()
    {
        InstanceState(x => x.CurrentState);

        Event(() => OrderCreated, e => e.CorrelateById(m => m.Message.OrderId));

        Initially(
            When(OrderCreated)
                .Send(ctx => new ReserveInventory(ctx.Message.OrderId))
                .TransitionTo(InventoryReserved));

        During(InventoryReserved,
            When(PaymentFailed)
                .Send(ctx => new ReleaseInventory(ctx.Saga.CorrelationId))   // 🔄 compensation
                .Finalize());
    }
}

// registration
x.AddSagaStateMachine<OrderStateMachine, OrderState>().EntityFrameworkRepository(r => r.ExistingDbContext<AppDbContext>());
```
> Sketch only — the original notes captured the *concepts*; details may need adapting to your MassTransit version.

---

## 5️⃣ Related topics (listed in notes to revisit)
- **Correlation conventions** (`CorrelationId` ↔ saga instance)
- **Competing consumers** (scale out)
- **Message ordering** (not guaranteed across competing consumers)
- **Dead Letter vs Error Queue** → [reliability](04-Reliability-Retry-DLQ-Outbox-Inbox.md)

---

## 🧠 Quick recall
- Saga = **stateful coordinator** for a **long-running, multi-service** workflow.
- Can't use one DB transaction → use **compensation** to undo.
- **Orchestration** (central state machine) vs **Choreography** (event-driven).
- Needs **CorrelationId**, **idempotent** steps, accepts **eventual consistency**.
