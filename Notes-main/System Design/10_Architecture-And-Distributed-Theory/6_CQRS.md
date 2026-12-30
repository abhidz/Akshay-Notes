# CQRS (Command Query Responsibility Segregation)

Implemented in this repo: commands use the domain model, queries use a DTO projection through `ICaseReadService`.
Previous: [5_Redis-Caching.md](../03_Caching-And-CDN/5_Redis-Caching.md).

---

## 1. Problem

One model (domain entity + repository + AutoMapper) serves both reads and writes.

| | Writes (commands) | Reads (queries) |
|---|---|---|
| Needs | Business rules, validation, domain events | Fast, flat, screen-shaped data |
| Loads | Full entity, tracked by EF | Only the columns the screen needs |
| Volume | Low (about 5-10%) | High (about 90-95%) |
| Scales by | Careful transactions | Replicas, cache, denormalized views |

What breaks with one model:
- Reads load full tracked entities they never modify (wasted memory and CPU).
- Read DTOs leak domain internals (`CaseType` exposed `DomainEvents`).
- A domain change for a business rule can break read screens, and the reverse.
- You cannot send reads to a replica or cache without mixing that into write code.

---

## 2. Solution: split the two paths

```text
Commands (CreateCase)        Queries (GetCase, GetCases)
        |                            |
        v                            v
 domain model + rules         ICaseReadService
 IRepository (tracked)        AsNoTracking + Select -> DTO
        |                            |
        v                            v
     Write DB  ------------->  Read DB (same DB today)
```

- **Command:** changes state, goes through the domain model, raises events.
- **Query:** changes nothing, skips the entity, returns exactly what the screen needs.
- Same DB is fine. The split is in code, not necessarily in infrastructure.

---

## 3. .NET mapping (this repo)

| Piece | Role |
|---|---|
| `CreateCaseCommand` + `CaseCreateCommandHandler` | Write: `CaseAggregate.Create` -> `IRepository.AddAsync` -> `IUnitOfWork.SaveChangesAsync` |
| `CaseCreatedDomainEvent` -> `CaseCreatedDomainEventHandler` | Publishes `CaseCreatedEvent` through the MassTransit EF Outbox (same transaction) |
| `GetCaseByIdQuery`, `GetCaseQuery` + handlers | Read: call `ICaseReadService` only |
| `ICaseReadService` (EC.Application) | Read contract, returns DTOs |
| `CaseReadService` (EC.Persistance) | `AsNoTracking().Select(...)` straight into `GetCaseQueryResponse`, no entity, no AutoMapper |
| `CaseTypeDto` | Replaces the domain `CaseType` in responses |
| `CachingBehavior` (Redis) | Still wraps cached queries; cache miss goes to `CaseReadService` |

Why the interface sits in Application and the implementation in Persistance: Application must not reference EF. Same idea as `IRepository<T>`.

Why EF loading into a DTO works: `.Select(c => new Dto {...})` makes EF generate `SELECT` for only those columns. No `Case` object is created or tracked.

---

## 4. Levels of CQRS

| Level | Reads go to | Cost |
|---|---|---|
| 1. Same DB, separate read path (this repo) | Same tables, no entity | None |
| 2. Read replica | Replica server (own connection string in `CaseReadService`) | Replication lag |
| 3. Separate read store | Denormalized tables / Elasticsearch, filled by events (MassTransit consumers) | Eventual consistency, more infra |

Only `CaseReadService` knows where data comes from, so moving to level 2 or 3 does not change the handlers.

---

## 5. Trade-offs

| Gain | Cost |
|---|---|
| Reads are faster and lighter | More classes and layers |
| Domain model stays clean, rules only | Two shapes of data to maintain |
| Reads and writes scale independently | Levels 2 and 3: stale reads right after a write |

Do not over-apply: a simple CRUD screen with no scale pressure does not need level 2 or 3.

---

## 6. AWS mapping

| Local | AWS |
|---|---|
| Same SQL Server for reads and writes | RDS/Aurora: writer endpoint for commands |
| `CaseReadService` connection string | Aurora reader endpoint (read replicas) for queries |
| Level 3 read store | OpenSearch / DynamoDB / ElastiCache, fed by events through SNS/SQS or MSK |

---

## 7. Crux

- Command = rules + tracked domain entity. Query = DTO projection, no tracking.
- `.Select` into a DTO means EF reads only the needed columns.
- Hide the read source behind an interface so replicas and read stores can be swapped in later.
- CQRS plus domain events plus outbox: commands write and publish reliably, queries stay fast.
