# 🛒 Saga — Real Order Flow with Rollback (Compensation)

> Code reference: `ProcessOrderSaga` project. **Each service (Order, Payment, Inventory, Shipping) lives in a separate repository**; the **Saga lives in the orchestrator repo**, where **command routing** is configured.

## 1️⃣ Happy path

```
1. Order Service      → sends PlaceOrder command                        ► starts the Saga
2. Saga               → sends ProcessPayment command
3. Payment Service    → processes → publishes PaymentProcessed
4. Saga               → consumes PaymentProcessed → sends ReserveStock
5. Inventory Service  → reserves   → publishes StockReserved
6. Saga               → consumes StockReserved   → sends ShipOrder
7. Shipping Service   → ships
8. Saga               → MarkAsComplete() ✅
```

## 2️⃣ Failure paths — compensating actions ↩️

| Where it fails | Event | Saga does |
|----------------|-------|-----------|
| **Payment fails** | `PaymentFailed` | **Cancel the order** (`CancelOrder`); no further steps |
| **Stock reservation fails** | `StockReservationFailed` | **Refund payment** + cancel order |
| **Shipping fails** | `ShippingFailed` | **Release stock** (`StockRollback`) + **refund payment** + cancel order |

```csharp
public async Task Handle(PaymentFailed message, IMessageHandlerContext context)
{
    Console.WriteLine($"Payment failed for Order {message.OrderId}. Initiating rollback.");

    await context.Send(new CancelOrder { OrderId = message.OrderId });      // compensating command
    // Optionally trigger a refund process
    await context.Publish(new RefundPayment { OrderId = message.OrderId });

    MarkAsComplete();                // complete the saga AFTER rollback actions
}
```
> ⚠️ **Rollback isn't automatic** — you must explicitly implement compensation logic (release stock, refund payment).
> `MarkAsComplete()` = "business process ended" — **whether success or failure** — ensuring no lingering sagas.

## 3️⃣ Routing — where it's configured

```csharp
// In the SAGA / orchestrator repo — the only place command routing is configured
routing.RouteToEndpoint(typeof(PlaceOrder),     "OrderService");
routing.RouteToEndpoint(typeof(ProcessPayment), "PaymentService");
routing.RouteToEndpoint(typeof(ReserveStock),   "InventoryService");
routing.RouteToEndpoint(typeof(ShipOrder),      "ShippingService");
```
- Routing = **which service handles which command**.
- Other services only handle **their own commands/events**; they **don't know the overall orchestration**.
- The saga *often* resides in the orchestrator service, but it's **not strictly limited to a "main repo"** — it depends on architecture.
- **Commands** = directives ("ReserveStock"); **events** = notifications ("StockReserved").

## 4️⃣ Saga key points
| Item | Detail |
|------|--------|
| **Saga location** | One repository — where the business workflow is managed |
| **Compensating command** | `CancelOrder` |
| **Optional event** | `RefundPayment` |
| **Failure event** | `PaymentFailed` triggers rollback |
| **Completion** | `MarkAsComplete()` → no lingering processes |
| **Idempotency** | Handlers must tolerate duplicates |

## 5️⃣ Event-driven ("choreography") vs this orchestration
- **Choreography:** services react to each other's events; no central brain.
- **Orchestration (this example):** the saga tells each service what to do and handles failures centrally. ✅ Better visibility for long flows.

## 🧠 Quick recall
- Saga sends commands, listens to events, **compensates** on failure, **completes** at the end.
- Routing lives in the saga's repo; services stay ignorant of the whole flow.
- See [Microservices failure handling](../Microservices/04-Failure-Handling-and-Distributed-Transactions.md).
