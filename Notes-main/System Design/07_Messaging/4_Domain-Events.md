# Domain Events

Related: [Outbox-Pattern.md](Outbox-Pattern.md), [ProductionPatternsRoadmap.md](ProductionPatternsRoadmap.md) (Phase 10).

## 1. What problem it solves

Before, the command handler published the integration event itself:

```csharp
await _caseRepository.AddAsync(caseAggregate.Case);
await _publishEndPoint.Publish(new CaseCreatedEvent { ... });   // handler must remember
await _unitOfWork.SaveChangesAsync(ct);
```

- Any other code that creates a `Case` (import job, second command) silently publishes nothing.
- The business fact "a case was created" lived in the application layer, not the domain.
- The handler knew about MassTransit and `EC.Message`, and grew with every side effect.

## 2. What it is

A **domain event** is an in-process message saying "something happened" in the domain. The entity records it and a handler reacts to it. It is not sent over RabbitMQ.

```
Case ctor --AddDomainEvent--> BaseEntity list
                                  |
SaveChanges --> DomainEventInterceptor (before commit)
                                  |  mediator.Publish
                                  v
   CaseCreatedDomainEventHandler --> IPublishEndpoint.Publish(CaseCreatedEvent) --> OutboxMessage
```

The outbox row and the case are saved in the same `SaveChanges`, so they commit or fail together.

| Type | Example | Lives in | Goes over RabbitMQ |
|---|---|---|---|
| Domain event | `CaseCreatedDomainEvent` | `EC.Domain` | No |
| Integration event | `CaseCreatedEvent` | `EC.Message` | Yes |
| Command | `StartScreeningCommand` | `EC.Message` | Yes (`Send`) |

## 3. BaseEntity and BaseDomainEvent: what and why

| Class | Role | Why |
|---|---|---|
| [BaseEntity](../../../CoreApplication/EC.Domain/BaseEntity.cs#L5-L14) | Holds the list of events the entity raised (`AddDomainEvent`, `ClearDomainEvents`). | Every entity gets the same mechanism, and the interceptor finds them all with `Entries<BaseEntity>()`. |
| [BaseDomainEvent](../../../CoreApplication/EC.Domain/Events/BaseDomainEvent.cs#L5-L8) `: INotification` | The message itself. Only this is an `INotification`. | MediatR can deliver it. It carries `OccurredOn`. |

`BaseEntity` is not an `INotification`. The entity raises messages, it is not one.

## 4. What changed in this repo

| Change | File |
|---|---|
| Entity raises the event in its constructor | [Case.cs](../../../CoreApplication/EC.Domain/Case.cs#L9-L17) |
| Event list on the base class | [BaseEntity.cs](../../../CoreApplication/EC.Domain/BaseEntity.cs#L5-L14) |
| Event class | [CaseCreatedDomainEvent.cs](../../../CoreApplication/EC.Domain/Events/CaseCreatedDomainEvent.cs) |
| Interceptor: collect, clear, publish before commit | [DomainEventInterceptor.cs](../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs#L7-L33) |
| Interceptor registered on the DbContext | [ServiceRegistration.cs](../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs#L23) |
| Handler maps domain event to integration event | [CaseCreatedDomainEventHandler.cs](../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs#L7-L18) |
| Command handler no longer publishes | [CaseCreateCommandHandler.cs](../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs#L26-L33) |

```csharp
// Case: the domain decides an event happened
AddDomainEvent(new CaseCreatedDomainEvent(Id));

// Interceptor: clear first (no double dispatch), then publish
entities.ForEach(e => e.ClearDomainEvents());
foreach (var domainEvent in events)
    await _mediator.Publish(domainEvent, cancellationToken);

// Handler: domain event -> integration event
await _publishEndpoint.Publish(
    new CaseCreatedEvent { CaseId = notification.CaseId, CorrelationId = notification.CaseId }, ct);
```

## 5. End-to-end flow (create case)

Overview:

```mermaid
graph TD
    A["Case ctor: AddDomainEvent"] --> B["SaveChangesAsync"]
    B --> C["DomainEventInterceptor, before commit"]
    C -->|"mediator.Publish"| D["CaseCreatedDomainEventHandler"]
    D -->|"IPublishEndpoint.Publish"| E["OutboxMessage row added"]
    B --> F["Case and Address rows added"]
    E --> G["One DB commit"]
    F --> G
    G --> H["MassTransit delivery service"]
    H --> I["RabbitMQ"]
    I --> J["Consumers"]
```

Detail:

```mermaid
sequenceDiagram
    participant API as CaseCreateCommandHandler
    participant CaseE as Case entity
    participant UoW as EcDbContext
    participant Int as DomainEventInterceptor
    participant H as CaseCreatedDomainEventHandler
    participant Outbox as OutboxMessage table
    participant MT as MassTransit delivery service
    participant RMQ as RabbitMQ

    API->>CaseE: create Case
    CaseE->>CaseE: AddDomainEvent CaseCreatedDomainEvent
    API->>UoW: AddAsync case, then SaveChangesAsync
    UoW->>Int: SavingChangesAsync before commit
    Int->>Int: collect events and ClearDomainEvents
    Int->>H: mediator.Publish CaseCreatedDomainEvent
    H->>Outbox: IPublishEndpoint.Publish adds outbox row
    UoW->>UoW: ONE commit for Case, Address and OutboxMessage
    MT->>Outbox: poll pending rows
    MT->>RMQ: publish CaseCreatedEvent, mark delivered
```

Steps:
1. The command handler creates the `Case`. Its constructor records `CaseCreatedDomainEvent` in the entity's list. Nothing is sent yet.
2. The handler adds the case to the repository and calls `SaveChangesAsync`.
3. EF calls `DomainEventInterceptor.SavingChangesAsync` before writing to the DB.
4. The interceptor finds tracked entities with events, clears their lists, then publishes each event with MediatR (in-process).
5. `CaseCreatedDomainEventHandler` runs and calls `IPublishEndpoint.Publish(CaseCreatedEvent)`. With the bus outbox this adds an `OutboxMessage` row to the same DbContext, it does not touch RabbitMQ.
6. EF commits the case, address and outbox row in one transaction.
7. After commit, MassTransit's delivery service reads the pending row, publishes it to RabbitMQ and marks it delivered. If RabbitMQ is down, the row waits and is retried.

If any step before the commit fails, nothing is saved and no event is sent.

### Gotchas
- `DomainEvents` on `BaseEntity` is `[NotMapped]`. Without it EF tries to map `BaseDomainEvent` as an entity and fails with "requires a primary key".
- Events are cleared before publishing so a retry or a second `SaveChanges` does not dispatch them twice.
- The domain event class must be the same type the handler subscribes to (one `EC.Domain.Events.CaseCreatedDomainEvent`), otherwise the handler never fires.

## 6. More code, on purpose

Each new event needs a domain event class and a handler. In return:
- The domain says what happened, and the handler decides what to do (separation of concerns).
- A new reaction (audit, read model) is a new handler, with no change to existing ones.
- The aggregate can be tested by checking `DomainEvents`, with no DB or bus.
- Not every domain event has to become an integration event.

## 7. MediatR `Send` vs `Publish`

MediatR's versions are in-process only.

| | MediatR `Send` | MediatR `Publish` |
|---|---|---|
| Message type | `IRequest` | `INotification` |
| Handlers | Exactly one | Zero or many |
| Returns | A response | Nothing |
| Use for | Commands and queries | Domain events |

| | MassTransit `Send` | MassTransit `Publish` |
|---|---|---|
| Goes to | One queue (`queue:<name>`) | The type exchange, all subscribers |

See [MassTransit-RabbitMQ-Topology.md](MassTransit-RabbitMQ-Topology.md) for the broker side.