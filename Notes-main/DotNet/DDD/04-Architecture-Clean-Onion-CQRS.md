# 🏗️ Architecture Styles — Onion, Clean Architecture & CQRS

> Context: *ASP.NET 6 REST API — Clean Architecture & DDD* (BuberDinner sample).

## 1️⃣ Onion / DDD layered architecture

> *Same as Onion architecture — the difference is the **DOMAIN is at the center instead of the DB**.*

```
          ┌──────────────── Presentation ────────────────┐
          │  Web API, MVC, Razor pages, SPA (Angular/React/Vue)  │
          └───────────────────────┬──────────────────────┘
                                  ▼
          ┌────────────────── Application ───────────────┐
          │  Use cases • Commands/Queries • Validation • Exceptions │
          └───────────────────────┬──────────────────────┘
                                  ▼
          ┌──────────────────── Domain ──────────────────┐
          │  Entities • Value Objects • Enums • Domain Events • Aggregates │
          │  (+ Repositories & Factories interfaces, Domain Services)      │
          └──────────────────────────────────────────────┘
          Infrastructure → Persistence, Identity, File system, System clock → DB
          (Presentation & Infrastructure depend on Application/Domain — never the reverse)
```

### Dependency rules (3 rings)
| Ring | Contents |
|------|----------|
| **1** | **Entity + Value Object + Domain Event + Aggregates** (core) |
| **2** | **Repositories + Factories + Domain Services** |
| **3** | **Application services / use cases** |

- **Ring 1 must have no idea about 2 and 3. Ring 2 must have no idea about 3.** → dependencies point **inward**.
- Domain = **most important part** of the app.
- **Application + Domain = Business layer.**

### Solution structure (CLI)
```
BuberDinner.Api            → Presentation (controllers)
BuberDinner.Contracts      → request/response DTOs
BuberDinner.Application    → use cases
BuberDinner.Domain         → domain model
BuberDinner.Infrastructure → persistence & external

dotnet sln add (all projects)
dotnet add BuberDinner.Api reference BuberDinner.Application BuberDinner.Contracts
dotnet add BuberDinner.Api reference BuberDinner.Infrastructure
dotnet run --project .\BuberDinner.Api\
```
*Use separate project / namespace / folders in one solution.*

---

## 2️⃣ Clean Architecture

- Has **use cases / actions** — the **Application project**.
- **By default follows SRP.**
- **Every action is a class** → many files, but simple ones.
- Has a **service**, e.g. in controller: `_service.AddCustomer();`
- **CQRS** is generally used with Clean Architecture:
  - **Separate classes** for **create, update and read**.
  - In general, **read classes have a flat structure** (instead of one-to-many relationships) **for performance**.
- "Market interfaces" — not used much.
- **Services are core.**

### CQRS in one picture
```
Command (write)  → CreateCustomerCommand → Handler → Domain → DB
Query   (read)   → GetCustomerQuery     → Handler → flat read model (DTO) → client
```

---

## 3️⃣ Patterns to know next (listed in notes)
- **API Gateway / BFF** (multiple clients/services)
- **Domain Events vs Integration Events**
- **Strangler Fig** (for migration)
- **Saga / Process Manager** → [Saga](../MassTransit/05-Saga.md)
- **Aggregate design + invariants**
- **Inbox / Idempotent consumer**, **Transactional Outbox** → [Reliability](../MassTransit/04-Reliability-Retry-DLQ-Outbox-Inbox.md)
- **Retry + DLQ + Poison message handling**
- **Observability patterns**
