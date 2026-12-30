# Inbox Pattern and Idempotent Consumers (MassTransit + EF Core)

Part of the hardening list, see [8_MassTransit-Hardening-Topics.md](8_MassTransit-Hardening-Topics.md) (Topic 1). Related: [2_Outbox-Pattern.md](2_Outbox-Pattern.md), [3_Outbox-Pattern-Duplicate-Events.md](3_Outbox-Pattern-Duplicate-Events.md).

---

## 1. Why duplicates happen

The broker guarantees **at-least-once** delivery, not exactly-once.

```text
1. Broker delivers CaseCreatedEvent
2. Consumer sends the email        (done)
3. Consumer crashes before Ack
4. Broker sees no Ack, redelivers
5. Consumer sends the email AGAIN  (duplicate)
```

The crash happens after the side effect and before the Ack, so the consumer cannot prevent it.

**Fix in one sentence:** make the consumer idempotent (processing twice = same result as once).

---

## 2. Inbox vs Outbox (receiving vs sending)

```text
Publisher side:  Outbox -> "never lose the message, never send without the DB commit"
Consumer side:   Inbox  -> "never process the same message twice"
```

- Inbox looks only at the incoming message, so it works for **commands and events** alike.
- Event with many consumers: key is `MessageId + ConsumerId`, so each consumer dedupes on its own.

---

## 3. Two ways to get idempotency: which is best?

| | Remember (Inbox) | Safe side effect (idempotency key) |
|---|---|---|
| Protects | Your consumer re-running | The actual outside call |
| Gap | Crash between "send email" and "save inbox row" still duplicates | None, the vendor dedupes |
| Needs | Your DB | Vendor support |

Rule of thumb:
1. Vendor supports idempotency keys (Stripe, many SMS APIs): send the key, e.g. `CaseId`. Most reliable.
2. Vendor does not (plain SMTP): use the inbox to cut duplicates, accept a rare one (fine for email).
3. Side effect in your own DB: unique constraint, cheapest and strongest.

The inbox cannot be fully atomic with an outside call, because the email is outside the DB transaction.

---

## 4. How the Inbox works (internal, MassTransit does it for you)

```text
Message arrives (MessageId = 123, ConsumerId = NotificationConsumer)

InboxState has a row for 123 + this consumer?
   NO  -> insert row, run consumer, mark Consumed
   YES -> skip, do not call the consumer, just Ack
```

No code needed for the skip.

---

## 5. The three tables

| Table | Role | Gets a row when |
|---|---|---|
| `InboxState` | Receiver dedupe | A consumer receives a message |
| `OutboxMessage` | Payload of messages waiting to be sent | A message is published or sent through the outbox |
| `OutboxState` | Delivery service bookkeeping (lock, progress) | Not per message, one row per outbox |

- Inbox = 1 table. Outbox = 2 tables (entries + progress).
- They come as a set. Create all three even in a receive-only service (outbox ones just stay empty).
- Outbox row is marked delivered after the **broker confirms** it got the message, not after the consumer processes it.

---

## 6. Setup and what each line does

```csharp
// DbContext: only creates the tables
protected override void OnModelCreating(ModelBuilder mb)
{
    mb.AddInboxStateEntity();
    mb.AddOutboxMessageEntity();
    mb.AddOutboxStateEntity();
}

// Program.cs
services.AddMassTransit(x =>
{
    // turns the feature on, registers the delivery background service
    x.AddEntityFrameworkOutbox<NotificationDbContext>(o =>
    {
        o.UseSqlServer();
        o.UseBusOutbox();   // only for publishing OUTSIDE a consumer (controller)
    });

    x.AddConsumer<CaseCreatedConsumer>();

    x.UsingRabbitMq((ctx, cfg) =>
    {
        cfg.ReceiveEndpoint("notification-case-created", e =>
        {
            // inbox dedupe + consumer outbox, both from this one line
            e.UseEntityFrameworkOutbox<NotificationDbContext>(ctx);
            e.ConfigureConsumer<CaseCreatedConsumer>(ctx);
        });
    });
});
```

| Line | Purpose |
|---|---|
| `Add...Entity()` | Table mapping only |
| `AddEntityFrameworkOutbox` | Enables the feature and delivery service |
| `UseBusOutbox()` | Outbox for publishes **outside** a consumer |
| `e.UseEntityFrameworkOutbox(...)` on receive endpoint | Inbox **and** outbox for publishes **inside** the consumer |

There is no separate "inbox" setting. The receive endpoint line enables the inbox (even if the consumer publishes nothing).

**Why a receive-only service still uses an "outbox" line (NotificationService):**
In MassTransit the inbox is part of the EF outbox feature. Inbox and outbox are not separate switches, they are two halves of the same transactional mechanism. `NotificationService` uses the outbox feature only for its inbox half.

```text
e.UseEntityFrameworkOutbox(...) does, per message:
1. Begin DB transaction
2. Check/insert InboxState (MessageId + ConsumerId)   <- inbox half
3. Run the consumer
4. Save messages the consumer published to OutboxMessage (none in NotificationService)  <- outbox half
5. Commit, then Ack
```

- Remove the line: no inbox, no dedupe, `InboxState` stays empty, a replay is processed twice.
- `OutboxMessage` and `OutboxState` must exist alongside `InboxState`, they just stay empty here.

---

## 7. Why controller and consumer are different (where I was stuck)

Same application, but two different **entry points**:

```csharp
// Entry point 1: HTTP request starts the work
[HttpPost]
public async Task Create(CreateCaseRequest req)
{
    _db.Cases.Add(...);
    await _publish.Publish(new CaseCreatedEvent(...));  // IPublishEndpoint, needs UseBusOutbox
    await _db.SaveChangesAsync();                       // case + message atomic
}

// Entry point 2: a broker message starts the work
public async Task Consume(ConsumeContext<CaseCreatedEvent> context)
{
    _db.Notifications.Add(...);
    await context.Publish(new NotificationQueuedEvent(...)); // needs e.UseEntityFrameworkOutbox
}
```

- Inside a consumer, MassTransit controls the whole flow (receive, run, commit, Ack), so the receive endpoint setting can wrap it in the outbox.
- In a controller, ASP.NET is in control, not MassTransit, so you opt in with `UseBusOutbox`.
- `context.Publish` exists only inside a consumer. In a controller use the injected `IPublishEndpoint`.

```text
Without UseBusOutbox:
  Consumer publishes   -> OutboxMessage   (works, if the endpoint has the setting)
  Controller publishes -> straight to RabbitMQ (no outbox, dual-write problem)
  Inbox                -> works
```

Which service needs what:
- **CaseService** (publishes from a controller): `UseBusOutbox`.
- **NotificationService** (only consumes): receive endpoint setting, no `UseBusOutbox`.

---

## Quick check

Why can the inbox not fully stop a duplicate email even when it is enabled?
(Answer: the email call is outside the DB transaction, so a crash between "send" and "save inbox row" still allows a re-send. Use an idempotency key to the vendor to close the gap.)

---

## 8. Implemented in NotificationService (same DB, own schema)

`EC_POC_DB` already has `dbo.InboxState / OutboxMessage / OutboxState` from `EcDbContext`. A second context creating the same tables would fail on `CREATE TABLE`, and sharing outbox tables risks two delivery services reading each other's rows. So `NotificationDbContext` puts its tables in a `notification` schema (`modelBuilder.HasDefaultSchema("notification")`), and its EF history table too.

Files: `NotificationDbContext.cs`, `NotificationDbContextFactory.cs` (design-time), `ServiceRegistration.cs`, migration `InitInbox`.

Create the tables (Package Manager Console runs from the solution folder, so a bare `dotnet ef` finds no project):

```powershell
# PMC, Default project = EC.NotificationService
Update-Database -Context NotificationDbContext

# or any terminal
dotnet ef database update --context NotificationDbContext --project "<path to EC.NotificationService project folder>"
```

Gotcha I hit: the same DB name exists on two servers (`(localdb)\MSSQLLocalDB` in appsettings.json, Docker `localhost,1433` in appsettings.Development.json). Check SSMS is connected to the same server the services write to, otherwise tables look empty.

Outbox proof: stop RabbitMQ, create a case, `dbo.OutboxMessage` and `dbo.OutboxState` get rows; start RabbitMQ and they are delivered.

---

## 9. Testing the dedupe (verified working)

Normal case: every new case = new message = new `MessageId` = handler runs + one new `InboxState` row. The inbox skips only when the **same MessageId** arrives again (redelivery after crash, manual replay, outbox re-publish).

The dedupe key is the envelope `MessageId`, NOT the payload (`CaseId` etc.). MassTransit generates a new `MessageId` (`NewId.NextGuid()`) on every `Publish`, on the publishing side. It travels in the envelope: `dbo.OutboxMessage.MessageId` (sender) = `notification.InboxState.MessageId` (receiver).

Temporary test code in `CaseCreatedDomainEventHandler` (reverted afterwards):

```csharp
var fixedId = Guid.Parse("11111111-1111-1111-1111-111111111111");
await _publishEndpoint.Publish(caseCreatedEvent, ctx => ctx.MessageId = fixedId, cancellationToken);
await _publishEndpoint.Publish(caseCreatedEvent, ctx => ctx.MessageId = fixedId, cancellationToken);
```

Result: handler ran once, `notification.InboxState` has 1 row. Putting the fixed id into the payload (`CaseId`) does nothing, the inbox ignores the payload.

Gotchas hit while testing:
- Two copies of NotificationService consuming the same queue (Docker `ec-notification` old image + VS F5): RabbitMQ splits messages between them, so some leave no row. Run only one copy.
- `.http` goes through the gateway to the Docker `ec-api` replicas; if those are stopped you get 502. Swagger hits the VS EcApi directly.
- With `UseEntityFrameworkOutbox`, MassTransit opens the DB transaction before calling the handler. A bad connection string fails before the breakpoint, so the handler is never hit.
- To repeat the test, delete the row from `notification.InboxState` or change the GUID.

---

## 10. Inbox retention window

`InboxState` rows are deleted by a background cleanup inside MassTransit after a window (default 30 minutes). No cleanup code needed.

```text
10:00  MessageId AAA consumed  -> InboxState row AAA
10:05  AAA redelivered         -> row exists, skipped
10:40  cleanup removes AAA
10:45  AAA redelivered         -> no row, handler runs AGAIN
```

```csharp
x.AddEntityFrameworkOutbox<NotificationDbContext>(o =>
{
    o.UseSqlServer();
    o.DuplicateDetectionWindow = TimeSpan.FromHours(1);   // default 30 minutes
});
```

| Window | Effect |
|---|---|
| Short | Small table, but a late duplicate slips through |
| Long | Safer, but bigger table and slower lookups |

Duplicates normally come from crash-and-redeliver or retry (seconds to minutes), so 30 minutes is usually fine. For duplicates that can arrive later, use a business-level guard (section 11).

---

## 11. Guards that do not expire (business code, nothing to do with MassTransit)

The inbox is time-limited and only protects the DB. Put the guard on the thing that must happen once.

**Unique constraint (side effect in your own DB):**

```csharp
modelBuilder.Entity<Notification>()
    .HasIndex(n => new { n.CaseId, n.Type })
    .IsUnique();

try
{
    _db.Notifications.Add(new Notification { Id = Guid.NewGuid(), CaseId = msg.CaseId });
    await _db.SaveChangesAsync();
}
catch (DbUpdateException ex) when (IsUniqueViolation(ex))   // SQL Server 2627 / 2601
{
    // already done: treat as success, do NOT rethrow (else retry -> _error)
}
```

**Idempotency key to the vendor (outside the DB):**

```csharp
request.Headers.Add("Idempotency-Key", $"case-created-{msg.CaseId}");   // stable, from business data
```

The key must come from business data (CaseId), never `Guid.NewGuid()`, otherwise every retry looks like a new request.

| Side effect | Best guard | Expires? |
|---|---|---|
| Row in your DB | Unique constraint | No |
| Vendor call (email, SMS, payment) | Idempotency key | Depends on vendor (often 24h) |
| Anything, as a first filter | Inbox | Yes (30 min default) |

Layer them: the inbox filters the common case cheaply, the unique constraint or vendor key is the real guarantee. Only the inbox is MassTransit; the other two are your own code and work with any broker.

---

## 12. Summary and interview angle

**Summary**
1. Brokers give at-least-once delivery, so duplicates are guaranteed. Make consumers idempotent.
2. Inbox = receive side dedupe (`MessageId + ConsumerId`). Outbox = send side reliability. Same EF feature, two halves.
3. Inbox cannot make "send email" and "mark processed" atomic, so a crash between them can still duplicate an outside call.
4. Inbox rows expire (default 30 min). Late duplicates need a business guard.
5. Real guarantee = unique constraint (own DB) or idempotency key (vendor).

**Interview answer (30 seconds)**
"The broker is at-least-once, so I assume duplicates. First layer is MassTransit's inbox, which dedupes on MessageId within a window. But it cannot cover side effects outside my DB, and rows expire, so the real guarantee is business-level: a unique constraint on the business key for DB writes, and a stable idempotency key for vendor calls. I treat a duplicate-key error as already done, not a failure."

**Follow-up questions to expect**
- Why not exactly-once? (Needs a transaction across broker, DB and vendor; not practical, so at-least-once plus idempotency.)
- Difference between inbox and outbox? (Receive dedupe vs reliable send.)
- Why must the idempotency key be stable? (Retries reuse the same code path; a random key looks like a new request.)
- What if the duplicate arrives after the window? (Inbox cannot help; unique constraint or vendor key does.)

---

## Done

- [x] Inbox implemented in NotificationService (own `notification` schema)
- [x] Dedupe proved with a fixed `MessageId` (handler once, 1 InboxState row)
- [x] Retention window and non-expiring guards covered
