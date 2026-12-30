# 2PC vs Saga (Distributed Transactions)

Concept note (theory + interview prep). Follows [13_REST-vs-gRPC-vs-GraphQL.md](../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md).
Related: existing saga / outbox notes in this folder's parent.

---

## 1. Problem

Placing an order touches three services, each with its own database:

```
OrderService   → create order   (Orders DB)
PaymentService → charge card    (Payments DB)
StockService   → reduce stock   (Stock DB)
```

In one DB, a transaction gives all-or-nothing. With 3 databases, one `BEGIN TRAN ... COMMIT` can't cover them.

```
Order created ✅ → Payment charged ✅ → Stock reduce FAILS ❌
→ customer paid, no stock, order exists. Inconsistent.
```

We need all-or-nothing **across services**: a **distributed transaction**.

## 2. Two-Phase Commit (2PC)

A **coordinator** asks every participant in two phases:

```
Phase 1 (Prepare): "Can you commit?" → each participant says yes and LOCKS its rows
Phase 2 (Commit):  all said yes → "Commit!"   |   any said no → "Rollback!"
```

All commit or all roll back (strong consistency). In .NET + SQL Server: **MSDTC** with `TransactionScope`:

```csharp
using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled);
await orderDb.SaveChangesAsync();      // DB 1
await paymentDb.SaveChangesAsync();    // DB 2 → promotes to a distributed transaction (MSDTC)
scope.Complete();                      // 2PC runs here
```

### Why 2PC is avoided across microservices
- After "prepare", every participant keeps its rows **locked** until the coordinator decides (slow, blocks others).
- **Coordinator is a single point of failure.** If it crashes between phase 1 and 2, participants are stuck and locked.
- **Doesn't scale:** more services = more waiting, the slowest one sets the speed.
- Every participant must support it (many REST APIs, Kafka, NoSQL stores don't).
- Services must all be up at the same time.

Not "bad practice" everywhere: still used for a few systems inside one trust boundary (e.g. two SQL Server databases with MSDTC).

## 3. Saga

No global transaction, no cross-service locks. Run a **sequence of small local transactions**; each service commits on its own. If a later step fails, run **compensating actions** to undo earlier steps.

```
1. OrderService   → create order (Pending)   ✅ committed
2. PaymentService → charge card              ✅ committed
3. StockService   → reduce stock             ❌ FAILS

Compensate (reverse order):
2'. PaymentService → refund
1'. OrderService   → cancel order
```

Compensation is a **business undo**, not a rollback (you can't un-commit a charge, you refund it):

| Step | Compensation |
|---|---|
| Create order | Cancel order |
| Charge card | Refund |
| Reduce stock | Add stock back |

Between steps the system is temporarily inconsistent (**eventual consistency**). The UI should show "Pending", not "Confirmed".

### Choreography vs Orchestration

The difference is **where the workflow logic lives**, not who writes code. MassTransit helps with both.

| | Choreography | Orchestration |
|---|---|---|
| Who knows the full flow | Nobody (spread across services) | The orchestrator |
| Key code | Many `IConsumer<...>` in different services | `MassTransitStateMachine`, `During`, `When`, `TransitionTo` |
| Messages | **Events** ("PaymentDone happened") | **Commands** ("ChargePayment, do it") |
| Who decides next step | Each service locally | The saga |
| Extra state | None | Saga state saved in a DB |
| Easy to follow | Hard (events everywhere) | **Easy** (one file shows the flow) |
| Add/change steps | Touch many services | Change one place |
| Best for | Simple flows, 2-3 steps | Longer flows, compensation, timeouts |

**Choreography code** (no state machine, only consumers; compensation is also a consumer):

```csharp
// OrderService
await db.SaveChangesAsync();
await bus.Publish(new OrderCreated(orderId));

// PaymentService: reacts to OrderCreated
public class OrderCreatedConsumer : IConsumer<OrderCreated>
{
    public async Task Consume(ConsumeContext<OrderCreated> ctx)
    {
        // charge card...
        await ctx.Publish(new PaymentDone(ctx.Message.OrderId));
    }
}

// StockService: reacts to PaymentDone
public class PaymentDoneConsumer : IConsumer<PaymentDone>
{
    public async Task Consume(ConsumeContext<PaymentDone> ctx)
    {
        if (!await TryReserve(ctx.Message.OrderId))
            await ctx.Publish(new StockFailed(ctx.Message.OrderId));
    }
}

// PaymentService: StockFailed → compensation
public class StockFailedConsumer : IConsumer<StockFailed>
{
    public async Task Consume(ConsumeContext<StockFailed> ctx) => await Refund(ctx.Message.OrderId);
}

// OrderService: StockFailed → cancel
public class OrderStockFailedConsumer : IConsumer<StockFailed>
{
    public async Task Consume(ConsumeContext<StockFailed> ctx) => await CancelOrder(ctx.Message.OrderId);
}
```

**Orchestration code** (one state machine holds the flow; services just do what they're told):

```csharp
public class OrderSaga : MassTransitStateMachine<OrderState>
{
    public OrderSaga()
    {
        Initially(When(OrderCreated)
            .Publish(ctx => new ChargePayment(ctx.Saga.OrderId))
            .TransitionTo(AwaitingPayment));

        During(AwaitingPayment,
            When(PaymentDone).Publish(ctx => new ReserveStock(ctx.Saga.OrderId)).TransitionTo(AwaitingStock),
            When(PaymentFailed).TransitionTo(Cancelled));

        During(AwaitingStock,
            When(StockFailed).Publish(ctx => new RefundPayment(ctx.Saga.OrderId)).TransitionTo(Cancelled));
    }
}
```

Choreography problems as it grows: adding a middle step touches several services; timeouts ("payment not done in 10 min → cancel") need extra work (one line in a saga); nobody can easily answer "what state is order 42 in?".
Rule: few steps → choreography; long flow with many compensations → orchestration. Customer onboarding saga in this repo uses orchestration.

### Saga trade-offs
- No locks, scales well, services stay independent and can be down temporarily (messages wait).
- Eventual consistency only.
- You must write compensations for every step, and they must be safe to repeat (**idempotent**).
- Harder to reason about and debug than one transaction.

## 4. Comparison

| | 2PC | Saga |
|---|---|---|
| Consistency | **Strong** | **Eventual** |
| Locks across services | Yes | **No** |
| Speed and scale | Slow, poor | **Fast, scales** |
| Coordinator failure | Participants stuck, locked | Saga state saved, resumes |
| Service availability | All up at the same time | Can be down temporarily |
| Failure handling | Automatic rollback | **You write compensations** |
| .NET | `TransactionScope` + MSDTC | MassTransit saga / consumers |
| Fits | Few systems in one trust boundary | Microservices |

When to use which:
- Microservices with separate databases → Saga.
- Two SQL DBs in the same company, low volume, strict all-or-nothing → 2PC acceptable.
- Best: design so most operations stay inside **one service and one DB**.

## 5. Interview Answer

"Across microservices I avoid 2PC because it holds locks, blocks on coordinator failure and doesn't scale. I use a **saga**: a series of local transactions with **compensating actions**, coordinated by **orchestration** (a MassTransit state machine) for longer flows or **choreography** (events) for simple ones. The cost is eventual consistency, and compensations must be idempotent."

## 6. Interview One-Liners

- 2PC = prepare (lock) then commit; strong consistency but blocking and a coordinator SPOF.
- Saga = local transactions + compensations; eventual consistency; no cross-service locks.
- Compensation = business undo (refund), not rollback; must be idempotent.
- Choreography = events, logic spread out. Orchestration = commands, logic in one saga.
- MassTransit supports both; the state machine is the orchestration form.
