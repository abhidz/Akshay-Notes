# Transactional Outbox Pattern

Status in this repo: **wired up, but one bug open (PK issue, section 5)**.

---

## 1. Problem: the dual write

One request must change **two systems**: the database (save the case) and the broker (publish `CaseCreatedEvent`). They cannot share one transaction.

| Order | What can go wrong |
|---|---|
| Publish, then save | Save fails -> event already sent -> **phantom event** (consumers act on a case that does not exist) |
| Save, then publish | Process dies or broker is down after commit -> **lost event** (case exists, nobody notified) |

Both are silent. For case management (SAR, investigations) a lost or false event is a compliance problem.

## 2. What: the outbox

Do not publish to the broker inside the request. Write the message to an `OutboxMessage` **table in the same database transaction** as the business data. A background service reads that table and publishes to RabbitMQ afterwards.

```text
Request:  [ BEGIN TX ]  INSERT Case  +  INSERT OutboxMessage  [ COMMIT ]   <- atomic
Later:    Delivery service  --read OutboxMessage-->  RabbitMQ  --mark delivered-->
```

## 3. Why

- Both writes are one DB transaction: **both happen or neither**.
- Broker down? Messages wait in the table and go out when it is back.
- Guarantee is **at-least-once**: duplicates are possible, losses are not. Consumers must be idempotent (inbox, next topic).

## 4. How: what we added in this repo

| # | Change | Where |
|---|---|---|
| 1 | NuGet `MassTransit.EntityFrameworkCore` | [EC.Persistance.csproj](../../../CoreApplication/EC.Persistance/EC.Persistance.csproj#L9) |
| 2 | Add the 3 MassTransit tables to the model | [EcDbContext.cs](../../../CoreApplication/EC.Persistance/EcDbContext.cs#L26-L29) |
| 3 | EF migration + update database | [AddMassTransitOutboxInbox migration](../../../CoreApplication/EC.Persistance/Migrations/20261008080537_AddMassTransitOutboxInbox.cs) |
| 4 | Register the EF outbox in MassTransit | [ServiceRegistration.cs](../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs#L21-L27) |
| 5 | Publish with `IPublishEndpoint` before `SaveChangesAsync`, on the **same scoped DbContext** | [CaseCreateCommandHandler.cs](../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs#L28-L33) |

### 4.1 DbContext model (`OnModelCreating`)

```csharp
modelBuilder.AddInboxStateEntity();    // dedupe table for consumers (InboxState)
modelBuilder.AddOutboxMessageEntity(); // the messages to deliver (OutboxMessage)
modelBuilder.AddOutboxStateEntity();   // delivery locks/state, lets several API instances share work (OutboxState)
```

### 4.2 Migration

```powershell
dotnet ef migrations add AddMassTransitOutboxInbox
dotnet ef database update
```

(Repo helpers: `Scripts/ef-migrate.ps1`, `Scripts/ef-update.ps1`.) Creates tables `InboxState`, `OutboxState`, `OutboxMessage`.

### 4.3 MassTransit registration

```csharp
services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<EcDbContext>(o =>
    {
        o.UseSqlServer();   // lock statements for SQL Server
        o.UseBusOutbox();   // IPublishEndpoint/ISendEndpoint now write to the outbox
    });

    x.UsingRabbitMq((context, cfg) => { /* host + ConfigureEndpoints */ });
});
```

`UseBusOutbox()` also registers the **background delivery service** that polls `OutboxMessage` and publishes to RabbitMQ.

### 4.4 Handler (no code change besides ordering rules)

```csharp
await _caseRepository.AddAsync(caseAggregate.Case);
await _publishEndPoint.Publish(new CaseCreatedEvent { ... }); // buffered, nothing sent to RabbitMQ yet
await _unitOfWork.SaveChangesAsync(cancellationToken);        // Case + OutboxMessage committed together
```

Rules that make it work:
- `IPublishEndpoint` and the repositories must use the **same scoped `EcDbContext`** (true here: `Repository`, `UnitOfWork`).
- The message is only persisted when **`SaveChangesAsync` runs**. No save, no event.
- Do not inject the bus (`IBus`) in handlers; it bypasses the outbox.

### 4.5 Optional tuning / ops

| Setting | Purpose |
|---|---|
| `o.QueryDelay` | How often the delivery service polls (default is about a second) |
| `o.DuplicateDetectionWindow` | Window for dropping duplicate message ids |
| Cleanup of delivered rows | Observed in testing: delivered rows disappear from `OutboxMessage`/`OutboxState` within seconds (section 4.7). Still monitor table size, especially if delivery is stuck |
| Metric to alert on | Age of the oldest undelivered `OutboxMessage` row (delivery lag) |

### 4.6 Quick verification

```sql
SELECT TOP 10 SequenceNumber, MessageType, SentTime, OutboxId, Body FROM OutboxMessage ORDER BY SequenceNumber DESC;
SELECT * FROM OutboxState;
```

Create a case, then check the row appears and the event reaches both consumers. Failure drill: stop RabbitMQ, create 100 cases, start RabbitMQ -> 100 events must arrive.

### 4.7 Proof: broker down, events not lost

Test done on this repo: RabbitMQ stopped, 5 cases created via the API.

**RabbitMQ down: the case is saved and the events wait in the DB.** `OutboxState` has 5 rows (`Delivered = NULL`) and `OutboxMessage` has 5 rows (sequence 10029-10033, `Properties` show the target exchange `EC.Message:CaseCreatedEvent`). The API call succeeded even though the broker was down.

![Outbox rows while RabbitMQ is down](images/outbox-rabbitmq-down.png)

**RabbitMQ started again: within a few seconds the rows are gone.** The delivery service published all 5 events, then removed the delivered rows. An empty outbox means everything was delivered (confirm in the RabbitMQ UI / consumer logs).

![Outbox tables empty after RabbitMQ restart](images/outbox-after-rabbitmq-start.png)

(Save the two screenshots in `Notes/images/` with the names above.)

### 4.8 The 3 tables

| Table | What | Why it exists | When you see rows |
|---|---|---|---|
| **`OutboxMessage`** | One row per message waiting to be sent: type, JSON `Body`, headers, destination, `MessageId`, `CorrelationId`. | This is the "mailbox" the delivery service reads. It is what makes publish part of the DB transaction. | Between `SaveChanges` and delivery to RabbitMQ (seconds normally, longer if the broker is down). |
| **`OutboxState`** | One row per outbox batch (your request/transaction). Links its messages through `OutboxId`; holds `LockId`, `Delivered`, `RowVersion`. | Delivery bookkeeping and locking: lets several API instances run the delivery service without sending the same batch twice, and keeps the order within a batch. | Same time as `OutboxMessage`. 1 case = 1 state row + its message rows (as in the screenshot: 5 + 5). |
| **`InboxState`** | One row per `(MessageId, ConsumerId)` a consumer has received. Tracks `ReceiveCount`, `Consumed`, `Delivered`. | **Consumer-side** deduplication: a redelivered message with the same id is skipped. Also used by a consumer's own outbox. | **Empty today**, because no consumer uses the EF inbox yet (only the API side is configured). Filled once consumers are set up (next topic). |

Rule of thumb: **Outbox tables protect the sender** (nothing is lost), **inbox table protects the receiver** (nothing is processed twice). All three live in the same DB as the business tables, because that is what makes the transaction possible.

---

## 5. Problem with the current code: the PK issue

```csharp
await _caseRepository.AddAsync(caseAggregate.Case);
await _publishEndPoint.Publish(new CaseCreatedEvent { CaseId = caseAggregate.Case.Id, ... }); // Id is still 0 here
await _unitOfWork.SaveChangesAsync(cancellationToken);
```

- `Case.Id` is an `int` **identity** column. The database assigns it during the insert, so before `SaveChanges` it is **0**.
- With the bus outbox the message body is serialized at `Publish` time, so the event stored in `OutboxMessage` carries `CaseId = 0`. Check `Body` to confirm.
- Publishing **after** `SaveChanges` gives the real id, but then the publish is no longer in the same transaction. That is the dual write again (unless wrapped, see option A).

## 6. Solutions

| Option | How | Verdict |
|---|---|---|
| **Guid id generated in the domain** | `Id = Guid.NewGuid()` in the `Case` constructor. Known before save, so one `Publish` + one `SaveChanges`. | **Recommended** |
| **+ Domain events from `SaveChanges`** | Aggregate raises `CaseOpened`; a `SaveChangesInterceptor` dispatches before commit; the handler publishes the integration event into the outbox. | **Industry standard**, combine with Guid |
| Business key | Keep `int` PK, add a `Guid` public id for events and APIs. | Good when int PK must stay |
| HiLo sequence | EF assigns `int` ids at `Add`, before save. | Works, ids have gaps |
| Explicit transaction, two saves | Begin TX, `SaveChanges` (get id), `Publish`, `SaveChanges`, commit. | Quick fix, clumsy |

### Target design (domain events)

```text
CaseCreateCommandHandler
   Case.Open(...)  --raises-->  CaseOpenedDomainEvent (in BaseEntity)
   AddAsync + SaveChangesAsync
        |
        v   SaveChangesInterceptor (before commit, same transaction)
   dispatch domain events (MediatR INotification)
        |
        v
   CaseOpenedDomainEventHandler -> Publish(CaseCreatedEvent)  -> OutboxMessage
        |
        v   COMMIT (Case + OutboxMessage together)
   Delivery service -> RabbitMQ
```

```csharp
// BaseEntity: collect and clear events
private readonly List<BaseDomainEvent> _domainEvents = new();
public IReadOnlyCollection<BaseDomainEvent> DomainEvents => _domainEvents;
protected void Raise(BaseDomainEvent e) => _domainEvents.Add(e);
public void ClearDomainEvents() => _domainEvents.Clear();
```

Rules: dispatch **before commit**, clear events after dispatch, keep in-transaction handlers light (no external calls).

---

## 7. Limits (what the outbox does not solve)

- **Duplicates:** at-least-once. Consumers need the **inbox** or natural idempotency.
- **Side effects outside the DB** (email, vendor call) are not covered; send them via a message through the outbox.
- **Consumer-side sends** (`Send(StartScreeningCommand)` in `CaseInvestigation`) are still direct, so they have the same dual-write risk until the inbox/outbox is added there.
- **Ordering:** roughly ordered only; do not depend on strict order.
- **Licence:** the repo uses MassTransit 9.2.3. v9+ is commercial; v8 is Apache-2.0. Decide consciously.

Related: [ProductionPatternsRoadmap.md](ProductionPatternsRoadmap.md) (Phase 0, 1, 2, 10), [Outbox-Pattern-Duplicate-Events.md](Outbox-Pattern-Duplicate-Events.md).
