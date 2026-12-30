# Outbox Pattern: Duplicate Event Processing (Idempotent Consumers)

Status in this repo: **not handled yet.** No consumer checks for repeats ([CaseCreateHandler](../../../CaseInvestigation/EC.CaseInvestigation.Console/Handlers/CaseCreateHandler.cs), [NotificationService handler](../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs), [StartScreeningCommandHandler](../../../ScreeningService/EC.ScreeningService/EC.ScreeningService/Handlers/StartScreeningCommandHandler.cs)). Every delivery runs the handler.

Related: [Outbox-Pattern](Outbox-Pattern.md).

---

## 1. Problem

The same message can reach a consumer **more than once**, even though the case itself was created exactly once. The primary key on `Cases` does not help: the duplicate is a second **delivery**, not a second insert.

Effect here: investigation started twice, screening started twice, two notification emails.

## 2. How duplicates occur

| # | Cause | What happens |
|---|---|---|
| 1 | **Outbox delivery retry** | Delivery service publishes the row to RabbitMQ, then crashes or times out before marking it delivered. After restart it publishes the same row again. |
| 2 | **Lost acknowledgement** | Consumer finishes, but the connection drops or the process dies before the ack reaches RabbitMQ. The broker redelivers. |
| 3 | **Consumer retry** | Handler does step A (saved, command sent), throws at step B, the retry runs the whole handler again, so A happens twice. |
| 4 | **Manual replay** | A message is moved from `_error` back to the queue after a fix. Can be hours or days later. |
| 5 | **Client retry** (different problem) | `POST /cases` sent twice gives 2 cases with 2 ids. Needs API idempotency keys, not a consumer check. |

```text
Broker -- deliver --> Consumer processes OK (saved, command sent)
                          X  crash / connection drop before ACK
Broker -- redeliver --> Consumer processes the SAME message again   (duplicate)
```

## 3. What: at-least-once, so consumers must be idempotent

RabbitMQ + outbox guarantee **no message is lost**, at the price that a message **may arrive twice**. Exactly-once delivery does not exist. The fix is on the consumer side: processing the same message twice must have the same effect as once (**idempotent consumer**).

## 4. Why it matters

Duplicate work is a business error in this domain: two screenings, two investigations, double notifications, double SAR filings.

## 5. Ways to handle it

| # | Way | Effort | Durable? | Best for |
|---|---|---|---|---|
| 1 | **Business check + unique constraint** (manual) | Low | Yes, forever | **Default for every consumer** |
| 2 | **Processed-messages table** (manual inbox) | Low-medium | Yes (until you archive) | No natural business key |
| 3 | **MassTransit EF inbox** | Medium (own DbContext + tables) | Only within `DuplicateDetectionWindow` (default about 30 min, verify) | Consumers that write to a DB **and** send follow-up messages |
| 4 | **Idempotency key to external system** | Low | Provider-dependent | Email / vendor API calls |

### 5.1 Business check + unique constraint (recommended)

Example: `ScreeningService` must start screening **once per case**.

Table with a **unique index** on the business key:

```csharp
// entity configuration
builder.HasIndex(x => x.CaseId).IsUnique();
```

Handler:

```csharp
public async Task Consume(ConsumeContext<StartScreeningCommand> context)
{
    var caseId = context.Message.CaseId;

    // 1. Fast path: already processed -> no-op
    if (await _db.ScreeningRequests.AnyAsync(x => x.CaseId == caseId))
    {
        _logger.LogInformation("Case {CaseId} already screened, skipping", caseId);
        return;
    }

    // 2. Claim + side effect in the SAME transaction
    _db.ScreeningRequests.Add(new ScreeningRequest(caseId));
    try
    {
        await _db.SaveChangesAsync();
    }
    catch (DbUpdateException) // unique index hit: another delivery won the race
    {
        _logger.LogInformation("Case {CaseId} processed concurrently, skipping", caseId);
        return;
    }
}
```

Why both parts:
- **The `AnyAsync` check alone is not safe.** Two deliveries can run at the same time, both pass the check, both insert.
- **The unique index is what really guarantees it.** The check is just a fast, polite path. In production, catch only the unique-violation error (SQL Server 2601/2627), not every `DbUpdateException`.

### 5.2 Processed-messages table (manual inbox)

Use when there is no business key. Key on `MessageId`:

```csharp
public class ProcessedMessage { public Guid MessageId { get; set; } public DateTime ProcessedAt { get; set; } }
// builder.HasKey(x => x.MessageId);   // PK = unique
```

```csharp
var messageId = context.MessageId!.Value;
_db.ProcessedMessages.Add(new ProcessedMessage { MessageId = messageId, ProcessedAt = DateTime.UtcNow });
// ... do the business changes on the same _db ...
await _db.SaveChangesAsync();   // duplicate delivery -> PK violation -> catch and skip
```

Pros: no expiry, easy to understand. Cons: only matches the same `MessageId`; add an archive job so the table does not grow forever.

### 5.3 MassTransit EF inbox

```csharp
x.AddEntityFrameworkOutbox<ScreeningDbContext>(o =>
{
    o.UseSqlServer();
    o.DuplicateDetectionWindow = TimeSpan.FromDays(1); // how long ids are remembered
});

cfg.ReceiveEndpoint("EC.ScreeningService", e =>
{
    e.UseEntityFrameworkOutbox<ScreeningDbContext>(context); // inbox + consumer outbox
    e.ConfigureConsumer<StartScreeningCommandHandler>(context);
});

// DbContext.OnModelCreating
modelBuilder.AddInboxStateEntity();
modelBuilder.AddOutboxMessageEntity();
modelBuilder.AddOutboxStateEntity();
```

- Records `(MessageId, ConsumerId)` in `InboxState` in the consumer's transaction, and skips the handler on a repeat.
- Also makes the consumer's own `Send`/`Publish` atomic with its DB changes (consumer outbox).
- **Limit:** remembers only for the window, so a replay after the window is not caught. Keep 5.1 as well.

### 5.4 External side effects (email, vendor)

A database transaction cannot undo a sent email. Options: send a stable idempotency key to the provider (`MessageId` or `CaseId`+type), or record `NotificationSent(CaseId, Type)` with a unique index **before** sending and send only if the insert succeeded.

---

## 6. Best way (what real projects do)

1. **Every consumer:** business check **plus unique constraint** (5.1). Simple, permanent, catches duplicates the inbox cannot (new `MessageId`, replays after hours).
2. **Add the MassTransit inbox/outbox** only for consumers that write to their own DB **and** publish or send follow-ups (for example `CaseInvestigation` sending `StartScreeningCommand`).
3. **External calls:** idempotency key.

A manual check is the easy part and covers most cases, but it only works with a **unique constraint**; "select then insert" alone loses to concurrent deliveries.

## 7. Per service here

| Service | Plan |
|---|---|
| ScreeningService | Table `ScreeningRequests` with unique `CaseId` (5.1) |
| CaseInvestigation | Unique `CaseId` on the investigation, plus EF inbox/outbox when it gets a DB (5.3) |
| NotificationService | `NotificationSent` table with unique `(CaseId, Type)` (5.4) |

## 8. Test

Re-deliver the same event 5 times (for example restart a consumer mid-processing, or re-publish the stored `OutboxMessage` body): expected 1 investigation, 1 screening, 1 notification. Also run two consumer instances at once to check the race.

Code samples above are illustrative: the consumer services have no database or DbContext yet, so the table and DbContext names (`ScreeningRequests`, `ScreeningDbContext`, `ProcessedMessage`) are proposals.
