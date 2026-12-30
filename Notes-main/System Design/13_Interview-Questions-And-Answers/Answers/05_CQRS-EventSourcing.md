# 05. CQRS and Event Sourcing: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 5)
Notes: [6_CQRS](../../10_Architecture-And-Distributed-Theory/6_CQRS.md), [6_CQRS-MediatR-Examples](../../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md), [27_Event-Sourcing](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** your own notes and code that show the idea.

**What your repo really has (so you only claim what is true)**
- CQRS **level 1**: commands go through the domain model (`CaseAggregate`, `IRepository`, `IUnitOfWork`), queries go through `ICaseReadService` and return DTOs with `AsNoTracking().Select(...)`. Same database. Verified in [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs).
- MediatR with one pipeline behavior only: [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs), registered with `AddOpenBehavior` in [ApplicationRegistration.cs](../../../../CoreApplication/EC.Application/Registration/ApplicationRegistration.cs).
- Domain events dispatched by an EF `SaveChangesInterceptor`, then published through the MassTransit EF outbox in the same transaction: [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs), [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs).
- **Not in the repo:** a validation behavior, a transaction behavior, a separate read database, projections, any event store. Event sourcing is a concept note only. So say "I would add X", not "I run X".

---

## 1. 🔥 You used CQRS in your project. Why? What would have been wrong with a plain service layer?

**Say it:**
"Reads and writes want different things. Writes need business rules, validation and domain events on a tracked entity. Reads are 90 percent or more of the traffic and want flat, screen-shaped data, only the columns needed, no tracking. With one shared model, reads loaded full tracked entities they never changed, the read DTO leaked domain internals, I once saw a case type DTO expose `DomainEvents`, and any rule change risked breaking a screen. A plain service layer is not wrong, but it tends to grow one big model that serves both, and then I cannot scale or cache the read side separately. So I split it: commands go through the aggregate, the repository and the unit of work. Queries go to a read service that projects straight into DTOs. It is the same database today, so the cost is a few more classes, and the benefit is I can later point the read service at a replica or a read store without touching the handlers."

**Why it's true:**
- `.Select(c => new Dto { ... })` makes EF generate SQL for only those columns. No entity is created or tracked, so less memory and CPU.
- The interface is in Application and the implementation is in Persistance, so Application does not reference EF.
- The split is in code first. Infrastructure split (replica, read store) is optional and comes later.
- Honest framing for the interview: CQRS here is a modest, level 1 split. I did it to learn and to keep the domain model clean, not because the load demanded separate stores.
- CQRS plus domain events plus outbox: commands write and publish reliably, queries stay fast.

```csharp
// Command side: rules and events
var caseAggregate = CaseAggregate.Create(request.Name, request.CaseType, request.City);
await _caseRepository.AddAsync(caseAggregate.Case);
await _unitOfWork.SaveChangesAsync(cancellationToken);

// Query side: no entity, no tracking
return _dbContext.Cases.AsNoTracking()
    .Where(c => c.Id == id)
    .Select(c => new GetCaseQueryResponse { Id = c.Id, Name = c.Name /* ... */ })
    .FirstOrDefaultAsync(ct);
```

**Trap:** *"So is that really CQRS? It is the same database."* → "Yes, CQRS is about separating the command and query models, not about two databases. Two databases is a later level with its own cost."

**More:** [6_CQRS.md, sections 1 to 4](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [6_CQRS-MediatR-Examples.md](../../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md) · [CaseCreateCommandHandler.cs (write)](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs) · [GetCaseByIdQueryHandler.cs (read)](../../../../CoreApplication/EC.Application/Case/Get/GetCaseByIdQueryHandler.cs) · [ICaseReadService.cs](../../../../CoreApplication/EC.Application/Case/Get/ICaseReadService.cs) · [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs)

---

## 2. When is CQRS over-engineering? Give me a case where you would refuse it.

**Say it:**
"When the app is simple CRUD, the read and write shapes are about the same, load is modest, and one team owns it. An admin screen over a table, a settings page, a small internal tool. There a service and EF is clearer, and CQRS only adds classes, handlers and two shapes of data to maintain. I would also refuse the heavy versions, a separate read store with projections and eventual consistency, unless I can name a measured problem it solves: reads that are far heavier than writes, a query that cannot be fast on the write schema, or a need to scale the sides independently. And I refuse it when the team does not have the discipline to run it. Eventual consistency bugs are hard. I would start with the light version: separate query code with projections, same DB, and only go further when numbers push me."

**Why it's true:**
- Costs: more types per feature, two models, mapping, more code review surface, and for level 2 and 3, stale reads and rebuild logic.
- Martin Fowler's warning, often quoted: for most systems CQRS adds risky complexity. Use it only in the parts of the system where it pays.
- MediatR is not CQRS. You can have MediatR with no real split, and CQRS with no MediatR. Do not add the library as a ritual.
- Apply per bounded context, not to the whole system. Use it on the heavy-read module and keep CRUD elsewhere.
- Your own note says it: do not over-apply, a simple CRUD screen with no scale pressure does not need levels 2 or 3.

| Situation | Choice |
|---|---|
| Simple CRUD, one team, low load | Plain service + EF |
| Rich rules on write, many read screens | CQRS level 1 (projections, same DB) |
| Read load heavy, replica helps | Level 2 (read replica) |
| Search-like or very different read shape | Level 3 (read store via events) |

**Trap:** *"Your own project is a case management CRUD app. Did you over-engineer it?"* → "It is a learning and reference project, so I used the patterns deliberately. In a real product I would apply level 1 where rules are rich and stop there until a measured need."

**More:** [6_CQRS.md, section 5 (trade-offs) and 7 (crux)](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [27_Event-Sourcing.md, intro](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) · [21_Onion-vs-Clean-Hexagonal.md](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md)

---

## 3. Same database, separate read model, vs separate read database: what does each buy you and cost you?

**Say it:**
"Same database with a separate read path, that is level 1. It buys clean code, lighter queries, and no consistency problem, because reads see committed writes immediately. It costs almost nothing in infrastructure, but reads and writes still compete for the same server. A read replica, level 2, buys read scale and isolates heavy reports from writes, but you pay replication lag, so reads right after a write can be stale. A separate read store, level 3, a denormalized database or a search index fed by events, buys the biggest gains: reads shaped exactly for the screen, a different technology like Elasticsearch, and independent scaling. It costs the most: eventual consistency, projection code, rebuild and replay tools, monitoring of the sync, and more infrastructure to run. So I go one level at a time and only when a measured problem asks for it."

**Why it's true:**
- Level 1 to 3 is a ladder. Only the read service knows where data comes from, so moving up does not change the handlers. That was a design goal in your repo.
- Separate DB also gives you failure isolation: a slow report cannot slow checkout.
- With level 3 you must handle: out-of-order or duplicate events (idempotent projection), poison events, a replay path, and schema versioning of events.
- Read store choices: denormalized SQL tables, Elasticsearch or OpenSearch for search, Redis for hot lookups.
- Ask "what is the stale-read story in the UI" before choosing level 2 or 3.

| Level | Buys | Costs |
|---|---|---|
| 1. Same DB, separate read code | Clean code, light queries, fresh reads | Same server load |
| 2. Read replica | Read scale, isolation | Lag, stale reads |
| 3. Separate read store | Shape, scale, tech choice | Eventual consistency, projection and ops cost |

**Trap:** *"Why not go straight to level 3 for future scale?"* → "Because I pay its full complexity today for a problem I do not have. Level 1 keeps the door open at near-zero cost."

**More:** [6_CQRS.md, section 4 (levels) and 6 (AWS mapping)](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [4_Database-Replication.md, section 3 (replication is not CQRS)](../../02_Database/4_Database-Replication.md) · [03_Database-Replication.md (answers)](03_Database-Replication.md) · [17_Search.md](../../02_Database/17_Search.md) · [CaseReadService.cs (the one swap point)](../../../../CoreApplication/EC.Persistance/CaseReadService.cs)

---

## 4. How do you keep a read model in sync and what does the user see during the gap?

**Say it:**
"The write side publishes an event after the change commits, and a projection consumer updates the read model. To make this reliable I use the outbox pattern, so the event is saved in the same database transaction as the change and cannot be lost if the process crashes. The consumer must be idempotent, because delivery is at least once, so it uses an inbox or a version check and applies each event once. It must also handle out-of-order events, usually with a version or sequence number per entity. During the gap, which can be milliseconds or seconds, the read model is stale. The user can see old data or not find a record they just created. I handle that in the UX and API: the command returns the id and the new state, so the screen does not need an immediate re-read, or I read from the write side for that user for a short time, or show the item as pending. I also measure the lag, the time from commit to projection, and alert when it grows."

**Why it's true:**
- Your repo already does the publishing half: the domain event is dispatched by the interceptor and published through the MassTransit EF outbox in the same transaction. The consumers (for example in `NotificationService`) use an inbox table.
- A projection is just a consumer. Make it a pure function of the event so it can be replayed.
- Lag metric: event timestamp vs the time the projection applied it.
- Rebuild: keep the ability to drop the read model and replay all events, or to rebuild from the write DB. Without that, a projection bug is permanent.
- Idempotent update example: `UPDATE ... SET ... WHERE Id = @id AND Version < @eventVersion`.

```csharp
public class CaseCreatedProjection : IConsumer<CaseCreatedEvent>
{
    private readonly ReadDbContext _db;
    public CaseCreatedProjection(ReadDbContext db) => _db = db;

    public async Task Consume(ConsumeContext<CaseCreatedEvent> ctx)
    {
        var m = ctx.Message;
        // Idempotent upsert: safe if the message is delivered twice
        var exists = await _db.CaseView.AnyAsync(x => x.Id == m.CaseId, ctx.CancellationToken);
        if (!exists)
        {
            _db.CaseView.Add(new CaseView { Id = m.CaseId, Status = "Open", Version = 1 });
            await _db.SaveChangesAsync(ctx.CancellationToken);
        }
    }
}
```

**Trap:** *"What if two events for the same case arrive in the wrong order?"* → "The projection checks the entity version. An older event is ignored, a gap in versions makes it wait or retry. Partitioning the queue by case id also keeps per-entity order."

**More:** [6_CQRS.md, section 4 (level 3) and section 7](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [27_Event-Sourcing.md, flow in .NET with a projection](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) · [Messaging notes folder (outbox, inbox)](../../07_Messaging/) · [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs) · [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs) · [NotificationService consumer: CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs)

---

## 5. MediatR pipeline behaviors: what cross-cutting concerns do you put there and what do you keep out?

**Say it:**
"A behavior wraps every request, like middleware for handlers, so I put concerns that apply to many requests and have no business meaning. Logging and timing, validation, caching of queries, transaction handling for commands, authorization checks, and metrics or tracing. In my project I have a caching behavior for queries marked with `ICachedQuery`: hit returns, miss calls the handler and stores, and any Redis error falls back to the database. What I keep out is business logic. If a rule is about the domain, like 'a closed case cannot be reassigned', it belongs in the aggregate, not in a behavior, because it would be hidden, hard to test, and applied by accident. I also keep out anything that changes the response shape in surprising ways, and anything slow or with side effects that the handler does not know about. Order matters: logging first, then validation, then caching or transaction."

**Why it's true:**
- Open generic behaviors (`AddOpenBehavior(typeof(X<,>))`) run in the order registered. The first registered is the outermost.
- Constrain with generics or marker interfaces so a behavior only applies where it should. `CachingBehavior<TRequest,TResponse> where TRequest : ICachedQuery` runs only for cached queries.
- Commands should not be cached. Queries should not open transactions. Use separate marker interfaces (`ICommand`, `IQuery`) to scope behaviors.
- Be careful with exceptions as flow control: a validation behavior that throws a `ValidationException` needs one place that maps it to a 400 response.
- Easy to over-use: each behavior adds overhead to every request and makes the call path harder to read.

```csharp
services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(CreateCustomerHandler).Assembly);
    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));       // outermost
    cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));    // illustrative, not in the repo yet
    cfg.AddOpenBehavior(typeof(CachingBehavior<,>));       // real, in the repo
});
```

**Trap:** *"Where do you put the business rule 'only the owner can close a case'?"* → "In the domain or the handler, with an authorization check. A behavior can check a generic permission, but the rule itself is domain logic and must be visible and testable there."

**More:** [6_CQRS-MediatR-Examples.md, sections 1 to 2 (binding and shapes)](../../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md) · [5_Redis-Caching.md, section 5 (.NET mapping)](../../03_Caching-And-CDN/5_Redis-Caching.md) · [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) · [ApplicationRegistration.cs (AddOpenBehavior)](../../../../CoreApplication/EC.Application/Registration/ApplicationRegistration.cs)

---

## 6. 🧠 Where do transactions and validation sit in a command pipeline?

**Say it:**
"Validation sits first, early, before any work or database call. There are two kinds. Input validation, shape and format, belongs in a behavior or at the API edge and fails fast with a 400. Business rule validation, the invariants, belongs in the domain model and runs inside the handler, because it needs the current state. The transaction wraps the handler, so the state change and the domain events commit together or not at all. The order is: logging, then validation, then the transaction, then the handler. In my project the unit of work calls `SaveChanges` at the end of the handler, and a `SaveChangesInterceptor` dispatches domain events just before the save, and the MassTransit EF outbox stores the outgoing message in the same transaction. So the data change and the message are one atomic commit. I do not have a validation behavior or a transaction behavior yet. I would add them, with the transaction behavior only for commands."

**Why it's true:**
- `DbContext.SaveChanges` is already one transaction for everything in that call, so a single save per command often needs no explicit transaction. A behavior with an explicit transaction is for multiple saves or for the outbox in a bus setup.
- Verified in your code: [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs) publishes domain events in `SavingChangesAsync`, so their handlers run before the commit. The handler publishes to MassTransit's outbox, which writes into the same `DbContext` transaction.
- Do not call external systems inside the transaction (HTTP, email). Use the outbox and let a consumer do it after commit.
- Retries: if the transaction can be retried (EF `EnableRetryOnFailure`), the unit of work must be repeatable and idempotent.
- Do not validate by reading then writing without protection. Use a unique constraint or `rowversion` for concurrency, because two requests can both pass a check.

```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest req, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var failures = (await Task.WhenAll(validators.Select(v => v.ValidateAsync(req, ct))))
            .SelectMany(r => r.Errors).Where(f => f is not null).ToList();
        if (failures.Count > 0) throw new ValidationException(failures);   // map to 400 in one place
        return await next(ct);
    }
}
```

**Trap:** *"Domain event handlers run inside SaveChanges. What if one of them calls an external API?"* → "That is a mistake. It would run before commit and could succeed even if the commit fails. External effects go through the outbox and run after commit."

**More:** [6_CQRS.md, section 3 (command flow with events and outbox)](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [5_Concurrency-Rowversion.md](../../02_Database/5_Concurrency-Rowversion.md) · [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs) · [UnitOfWork.cs](../../../../CoreApplication/EC.Persistance/UnitOfWork.cs) · [CaseCreateCommandHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs) · [Persistance ServiceRegistration.cs (UseBusOutbox)](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs)

---

## 7. When would you use event sourcing and when would you absolutely not?

**Say it:**
"Event sourcing stores every change as an immutable event and derives the current state by replaying them. I would use it where history is the core of the domain: regulated systems where I must prove exactly what happened and when, like a case investigation an auditor reviews months later, where I need the state at any past moment, where I want to fix a bug by correcting code and replaying, or where many different views must be built from the same history. I would absolutely not use it for plain CRUD, for simple apps where an audit log is enough, when the team has no experience with it, when data must be erased on request such as privacy deletion without a plan for that, or when the main need is just a message bus. For my case management app I would use a normal table with an audit log. A bank also does not need it to compute balances: an append-only transactions table with a sum or balance column is enough."

**Why it's true:**
- Real costs: snapshots, projections, event versioning, harder ad-hoc queries (you query projections, not the event stream), eventual consistency, steeper learning curve, and tooling.
- Event sourcing is not the same as event-driven architecture, outbox, audit log or an append-only ledger. People mix these up in interviews.
- Privacy: immutable events and the right to erasure conflict. Common solutions are crypto-shredding (encrypt personal data per subject and delete the key) or keeping personal data out of events. Plan this before you start.
- Concurrency: use an expected stream version on append for optimistic concurrency.
- Good fit signals: audit is a feature not a log, temporal queries, complex workflow state, need to rebuild read models often.

| Use | Avoid |
|---|---|
| Regulated audit, "prove what happened" | Plain CRUD |
| Time travel, replay to fix bugs | Audit log already enough |
| Many derived views from one history | Team new to it, tight deadline |
| Long-lived workflows with complex state | Heavy privacy deletion with no plan |

**Trap:** *"Isn't event sourcing just an audit log?"* → "No. In an audit log the table is the truth and the log is a side copy that can disagree after a bug. In event sourcing the events are the only truth and state is derived."

**More:** [27_Event-Sourcing.md (whole note, especially 'Not the same as other patterns', 'When it is worth it', 'Costs' and the interview answer)](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) · [6_CQRS.md](../../10_Architecture-And-Distributed-Theory/6_CQRS.md)

---

## 8. How do you fix a bug in event-sourced data when a past event was wrong?

**Say it:**
"I never edit or delete the past event, because the store is append-only and that is the whole point. First I separate two cases. If the bug is in the code that interprets events, the fix is to correct the code and replay, since state is derived, and the read models are rebuilt from the same events. If the event itself carries wrong data, I write a compensating event, for example `CaseAssignmentCorrected`, that states the right value and the reason, so history shows both the mistake and the fix. For a wrong event that is rare and has to go, there are two heavier options: an upcaster that rewrites it on read, so old data is transformed to the new meaning without touching storage, or, as a last resort, a controlled migration into a new stream with the correction recorded, which I would audit and approve. And I always rebuild and compare the projections afterwards."

**Why it's true:**
- Compensating events keep the audit trail honest. An auditor sees what the system believed at the time and what it later corrected.
- Upcasting means converting old event versions to the current shape when reading. It handles schema or meaning changes.
- Replay needs the projections to be deterministic and rebuildable. Test this regularly, not only in an emergency.
- Side effects in projections, such as sending emails, must not rerun on replay. Keep projections pure, and separate side-effect handlers.
- Rebuild strategy: build the new projection next to the old one, catch up, switch over, then drop the old. No downtime.

```csharp
public record CaseAssigned(Guid CaseId, string To);
public record CaseAssignmentCorrected(Guid CaseId, string CorrectOwner, string Reason);   // compensating event

public void Apply(object e)
{
    switch (e)
    {
        case CaseAssigned a:            Owner = a.To; break;
        case CaseAssignmentCorrected c: Owner = c.CorrectOwner; break;   // later event wins
    }
}
```

**Trap:** *"Can't you just update the wrong row in the event table? It is SQL after all."* → "Technically yes, but it breaks the guarantee that history is immutable, can break stream hashes or checksums, and destroys trust in the audit trail. Only a reviewed, recorded migration is acceptable."

**More:** [27_Event-Sourcing.md (replay and projection sections; 'fix a bug by fixing the code and replaying')](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md)

---

## 9. How do you query "current state" fast in an event-sourced system?

**Say it:**
"I do not replay events for screens. I keep a projection, an ordinary read table built from the events, and the queries run against that, so they are as fast as in any CRUD app. That is where CQRS and event sourcing meet: events on the write side, a projection on the read side. For the write side, when a command needs the current state of one aggregate to check a rule, I load that one stream's events and replay them, which is cheap when a stream has tens or hundreds of events. For long streams I use snapshots: store the state every N events, and replay only from the last snapshot. The projection is derived, so I can drop it and rebuild it from the events, and I can have several projections for different needs, one for screens, one for search, one for reports."

**Why it's true:**
- Replaying one aggregate with a few hundred events takes microseconds to a few milliseconds. Replaying the whole store per query would not scale.
- Snapshot rule of thumb: every 50 to 500 events, depending on event size and replay cost. Measure.
- Projection updates can be inline (same transaction as the append, strong consistency, but couples them) or async through a consumer (eventual consistency, more scalable). Choose per read model.
- Libraries do this for you: Marten on PostgreSQL, or EventStoreDB. On SQL Server you build the store and projections yourself (verify the current options before recommending a library).
- Event store table sketch: `StreamId`, `Version` (unique per stream, gives optimistic concurrency), `Type`, `Data`, `Timestamp`.

```csharp
// Projection update: ordinary table, ordinary query
public Task Handle(CaseClosed e) =>
    _db.CaseView.Where(x => x.Id == e.CaseId)
        .ExecuteUpdateAsync(s => s.SetProperty(x => x.Status, "Closed"));

var c = await _db.CaseView.AsNoTracking().FirstOrDefaultAsync(x => x.Id == id, ct);   // fast read
```

```sql
-- Append with optimistic concurrency: unique (StreamId, Version) rejects a concurrent writer
CREATE TABLE EventStore (
  StreamId uniqueidentifier NOT NULL,
  Version  int              NOT NULL,
  Type     nvarchar(200)    NOT NULL,
  Data     nvarchar(max)    NOT NULL,
  CreatedUtc datetime2      NOT NULL,
  CONSTRAINT PK_EventStore PRIMARY KEY (StreamId, Version));
```

**Trap:** *"The projection is behind. A command reads the projection to decide. Problem?"* → "Yes, never decide from a projection. Commands decide from the aggregate's own events, which are the source of truth. The projection is only for reads."

**More:** [27_Event-Sourcing.md, 'Real systems often do both' and 'Flow in .NET with a projection'](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) · [6_CQRS.md, section 4](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) · [5_Concurrency-Rowversion.md](../../02_Database/5_Concurrency-Rowversion.md)

---

## 10. How do you version events when the schema changes?

**Say it:**
"Events are stored forever, so old events must stay readable. My rules: never change or delete the meaning of an existing event type. For additive changes, a new optional field, I just add it, and old events deserialize with a default. For breaking changes I create a new event type or a new version, like `CaseAssignedV2`, and keep the old one. Then I write an upcaster, a small function that converts an old event to the current shape when it is read, so the rest of the code only deals with the latest version. I store the event type name and a version with each event, I make deserialization tolerant of unknown fields, and I test with a set of real old events as fixtures. If I truly need to rewrite history, I do a copy-and-transform migration into a new stream, not an in-place update. The same discipline applies to events that cross services, which are public contracts."

**Why it's true:**
- Weak schema (JSON) with tolerant reader is the usual approach. Strict binary schemas (Avro, Protobuf) bring compatibility rules and a schema registry.
- Upcasting chain: V1 to V2 to V3, applied in order on read. Keep each step small and tested.
- Avoid renaming types, because the type name is the key used to find the class on deserialization. Keep a type-name map, not the CLR name.
- Consumers on other services: add fields, do not remove or repurpose them, and give consumers time to upgrade (expand then contract, the same idea as database migrations).
- Rebuilding a projection after a change is the moment hidden version bugs show up, so rehearse it.

```csharp
public record CaseAssignedV1(Guid CaseId, string To);
public record CaseAssignedV2(Guid CaseId, string To, string AssignedBy);

static object Upcast(object e) => e switch
{
    CaseAssignedV1 v1 => new CaseAssignedV2(v1.CaseId, v1.To, AssignedBy: "unknown"),   // sensible default
    _ => e
};

foreach (var raw in events) aggregate.Apply(Upcast(Deserialize(raw)));
```

**Trap:** *"Can I just rename a property in the event class?"* → "Not without a mapping. Old JSON still has the old name, so the value is lost or defaulted silently. I add the new name, keep reading the old one, and upcast."

**More:** [27_Event-Sourcing.md, 'Costs' (event versioning)](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) · [EC.Message events folder (public message contracts in your repo)](../../../../CoreApplication/EC.Message/) · [Messaging notes folder](../../07_Messaging/)

---

### Quick recall
CQRS: commands through the aggregate, queries as DTO projections, same DB at level 1, only the read service changes when you move to replica or read store. Refuse it for plain CRUD. Levels: same DB (fresh), replica (lag), read store (eventual, most work). Sync read model: outbox, idempotent consumer, version checks, return state from the command, measure lag. Behaviors: logging, validation, caching, transaction; keep business rules in the domain. Order: validate first, transaction wraps handler, events and outbox commit together; no external calls inside. Event sourcing for audit-heavy, replay and time-travel needs; not for CRUD. Wrong past event: compensating event or upcaster, never edit history. Current state: projection plus snapshots. Versioning: additive changes, new type for breaking changes, upcasters, tolerant reader.

Next: Topic 6, CDN.
