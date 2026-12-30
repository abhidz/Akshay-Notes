# 🎭 NServiceBus Sagas — Stateful Message Handlers

> **Saga** = a mechanism for **long-running business processes** that need to **coordinate multiple messages/services**. **Unlike message handlers, sagas require state.**
> Think of sagas as **policies** (name them `ShippingPolicy`).

## 1️⃣ Why sagas?

- Message handlers are **stateless**, many business processes are **not**.
- **Scenario:** *how do we ship an order when we must wait for BOTH `OrderPlaced` AND `OrderBilled`?* (arrive in **any sequence** due to async nature — `OrderBilled` can arrive first!)
- Also: *how to create a delay and trigger an action at some point in the future?* (**timeouts**)
- Need a **message-driven state machine / orchestration engine** (= **process manager** pattern).
- **When:** *any process with **more than one remote call** → use a saga.*
- Lets you **make decisions based on what happened minutes, hours, or even years ago**.
- Handles business transactions spanning services **without distributed transactions**; uses **compensating actions** to maintain consistency.

### Without a saga vs with
| Monolith (RPC) | Microservices + saga |
|----------------|----------------------|
| Sales calls Billing, then Shipping directly | Sales knows **nothing** about next steps; no direct calls |
| Everything on one button click | **Policy/saga** handles messages from different endpoints in **one place** |

---

## 2️⃣ Saga building blocks

```csharp
public class ShippingPolicyData : ContainSagaData           // saga data (state)
{
    public string OrderId { get; set; }                     // correlation property
    public bool IsOrderPlaced { get; set; }
    public bool IsOrderBilled { get; set; }
}

public class ShippingPolicy : Saga<ShippingPolicyData>,
    IAmStartedByMessages<OrderPlaced>,      // can START the saga
    IAmStartedByMessages<OrderBilled>       // this one can start it too!
{
    protected override void ConfigureHowToFindSaga(SagaPropertyMapper<ShippingPolicyData> mapper)
    {
        mapper.ConfigureMapping<OrderPlaced>(m => m.OrderId).ToSaga(s => s.OrderId);
        mapper.ConfigureMapping<OrderBilled>(m => m.OrderId).ToSaga(s => s.OrderId);
    }

    public Task Handle(OrderPlaced message, IMessageHandlerContext ctx)
    {
        Data.IsOrderPlaced = true;
        return ProcessOrder(ctx);
    }

    public Task Handle(OrderBilled message, IMessageHandlerContext ctx)
    {
        Data.IsOrderBilled = true;
        return ProcessOrder(ctx);
    }

    private async Task ProcessOrder(IMessageHandlerContext ctx)
    {
        if (Data.IsOrderPlaced && Data.IsOrderBilled)
        {
            await ctx.SendLocal(new ShipOrder { OrderId = Data.OrderId });
            MarkAsComplete();                 // saga finished
        }
    }
}
```

| Piece | Purpose |
|-------|---------|
| **`Saga<TData>`** | Base class; `TData` = saga data type |
| **`ContainSagaData`** | Convenience base that **auto-provides** `Id`, `Originator`, `OriginalMessageId`. (You *could* implement `IContainSagaData` yourself — but this is easier.) |
| **Saga data** | All state as **properties** on the data class; **private to the saga** (no other component can use it); can be a **nested class** inside the saga (verify persistence/serialization supports nested classes) |
| **`IAmStartedByMessages<T>`** | Message that can **start** a saga instance (already implements `IHandleMessages<T>`) |
| **`IHandleMessages<T>`** | Requires a **saga instance to already exist** |
| **`ConfigureHowToFindSaga`** | Maps incoming message → saga instance by a property (e.g. `OrderId`) |
| **`Data`** | Current saga data inside the saga (`Data.IsOrderPlaced = true`) |
| **`MarkAsComplete()`** | Finish the saga |
| **Timeouts** | `RequestTimeout(...)` / `ctx.RequestTimeout<T>(...)` to trigger later |

### 🧠 How NServiceBus finds a saga instance
1. Message arrives → looks for **an existing saga matching** the mapping.
   Internally: `SELECT * FROM SagaDataTable WHERE SagaPropertyName = @MessagePropertyValue`.
2. **Found** → handle it.
3. **Not found** → if message type implements `IAmStartedByMessages<T>` → **create new instance**.
4. **Not found and can't start** → message is **discarded** — assumed to belong to an **already-finished saga** ("out-of-date message").

> ⚠️ **Make *both* messages able to start the saga!** If only `OrderPlaced` can start it and `OrderBilled` arrives first, it would be **ignored/discarded**, and then when `OrderPlaced` arrives a new saga would start but its partner would never arrive.
> → "Ensure we are not making assumptions about which message comes first."

### State persistence
- Saga state is **persisted in a database** (SQL, RavenDB, NHibernate, Azure storage; `InMemoryPersistence` for dev) so the saga **resumes** when the next message arrives.
- Reorganize: delete `OrderPlacedHandler.cs` and `OrderBilledHandler.cs`; combine into `ShippingPolicy`.

---

## 3️⃣ Saga lifecycle

```
Start (initiating message, e.g. OrderPlaced)
   → Maintain state across messages (persisted)
   → Handle follow-up events / send commands
   → Complete (MarkAsComplete) — success OR failure
```
- **Avoid hanging sagas:** if not marked complete, it stays active in persistence → resource issues.
- ⚠️ **`MarkAsComplete()` ≠ success.** It just means the saga **finished processing** (success or failure).
- Resources: *docs.particular.net/tutorials/nservicebus-sagas* (2-timeouts).

→ Full e-commerce example with rollback: [Saga Order Example](04-Saga-Order-Flow-and-Compensation.md).
→ Compare: [MassTransit Saga](../MassTransit/05-Saga.md).
