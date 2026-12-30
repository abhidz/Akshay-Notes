# 🛡️ Reliable Messaging — Retry, DLQ, Outbox, Inbox & Idempotency

> **Goal = never lose important events/commands, and never process the same one twice incorrectly.**

```
Retry   → handle temporary failures
DLQ/Error queue → store messages that still fail
Outbox  → reliable SENDING           (sender side)
Inbox   → duplicate protection       (consumer side)
Idempotency → business-level duplicate safety (our code)
```
Together they provide **reliable messaging**.

---

## 1️⃣ Retry 🔁 — *Try again*

```csharp
cfg.ReceiveEndpoint("email-queue", e =>
{
    e.UseMessageRetry(r => r.Interval(3, TimeSpan.FromSeconds(5)));   // 3 attempts, 5 s apart
    e.Consumer<EmailConsumer>();
});

// Or globally for all endpoints
cfg.UseMessageRetry(r => r.Interval(3, TimeSpan.FromSeconds(5)));
```
Policies: `Immediate`, `Interval`, `Incremental`, `Exponential`.
> Retry can cause **duplicate processing** → need idempotency.

## 2️⃣ Error Queue / Dead Letter Queue 💀

> Still failing after **all retries**? → message moves to the **`_error` queue** (MassTransit) so nothing is lost; inspect/replay later.

| | **Error queue** (`<queue>_error`) | **Dead Letter Queue (DLQ)** (`_skipped`/broker DLQ) |
|---|-----------------------------------|----------------------------------------------------|
| Meaning | Messages that **failed after all retries** | Messages **expired / rejected / un-consumable** (e.g. TTL, no consumer) |
| Who handles | You (inspect, fix, **move back**) | Broker-level handling |

---

## 3️⃣ ⚠️ The Dual Write Problem

> **Dual Write** = a business operation writes to a **database** and to a **message broker** separately. If one succeeds and the other fails → **inconsistent system**.

**Example — customer places an order:**
```csharp
_db.Orders.Add(order);
await _db.SaveChangesAsync();                                  // ✅ 1. Order saved in DB
await _publishEndpoint.Publish(new OrderCreated(order.Id));    // ❌ 2. Publish fails!
```
→ Order exists, but **Inventory/Payment never learn about it**.

> Can't solve with a single SQL transaction — **DB and RabbitMQ are different technologies**.

---

## 4️⃣ Outbox Pattern 📤 — **reliable sending** (sender side)

> Save the **business data + the outgoing message in the *same DB transaction***; publish it to the broker **later, reliably**.

```
Order Saved ┐  same SQL transaction
OutboxMessage┘
      ↓
Outbox delivery service → RabbitMQ   (retries until delivered)
```
✅ **No message is lost** (Outbox = protect message sending).

### Enable in MassTransit (EF Core)
```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<AppDbContext>(o =>
    {
        o.UseSqlServer();
        o.UseBusOutbox();          // all outgoing messages go through the Outbox first
    });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost");
        cfg.ConfigureEndpoints(context);
    });
});
```
```csharp
_db.Orders.Add(order);
await _publishEndpoint.Publish(new OrderCreated(order.Id));   // goes to OutboxMessage table
await _db.SaveChangesAsync();                                  // ONE transaction: Order + OutboxMessage
```
**Tables:** `Order` + `OutboxMessage` (+ `OutboxState`, `InboxState`).

---

## 5️⃣ Inbox Pattern 📥 — **duplicate protection** (consumer side)

> MassTransit **keeps track of processed `MessageId`s** (infrastructure-level) → **same message arriving twice** isn't processed twice by the consumer.

```
Message arrives → Already processed? (MessageId in InboxState)
                      ├─ Yes → Ignore
                      └─ No  → Execute Consumer
```
- Without Inbox, the consumer runs **twice** → you'd need **manual checks everywhere**.
- Delivery guarantee behind it: **At-Least-Once delivery** (message may arrive more than once).

---

## 6️⃣ Idempotency (business-level) 🧮

> Processing the **same message multiple times produces the same business result**. Prevents duplicates from retries, redelivery, broker failures.

- **Usually business logic written by us.**
- Same message can arrive many times, **but the business action happens only once.**

**Typical implementation:**
1. **Check existing record** — already processed? → `return;`
2. **Unique constraint/index** (e.g. on `OrderId`) as a safety net
3. **`ProcessedMessages` table** — store `MessageId` + `ProcessedDate`

```csharp
public async Task Consume(ConsumeContext<OrderCreated> ctx)
{
    var already = await _db.ProcessedMessages.AnyAsync(x => x.MessageId == ctx.MessageId);
    if (already) return;                         // 👈 idempotent guard

    // ... business action ...
    _db.ProcessedMessages.Add(new ProcessedMessage(ctx.MessageId!.Value, DateTime.UtcNow));
    await _db.SaveChangesAsync();
}
```

### Inbox vs Idempotency
| | **Inbox** | **Idempotency** |
|---|-----------|-----------------|
| Level | **Infrastructure** (MassTransit) | **Business** (our code) |
| Check | MessageId processed? | Has the business action happened already? |
| Protects | Same message delivered twice | Same business effect applied twice |

---

## 7️⃣ 🧭 Cheat-sheet

| Problem | Solution |
|---------|----------|
| Temporary failure | **Retry** |
| Still failing after retries | **Error / Dead-letter queue** |
| DB + broker not atomic (**dual write**) | **Outbox** (sender) |
| Same message delivered twice | **Inbox** (consumer) |
| Same business action applied twice | **Idempotent consumer** |
| Delivery guarantee | **At-least-once** + dedup = effectively-once |
| Competing consumers / message ordering | Scale out, but ordering isn't guaranteed across instances |

---

## 🧠 Quick recall
- **Outbox = Sender-side** protection (atomic DB+message).
- **Inbox = Consumer-side** duplicate protection.
- **Idempotency = our business code.**
- Retry → DLQ/error queue when exhausted.
