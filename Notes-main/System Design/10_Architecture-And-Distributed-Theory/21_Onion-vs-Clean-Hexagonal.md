# Onion vs Clean Architecture, and Hexagonal in Short

## 1. What both share

- Dependencies point **inward**; the domain depends on nothing.
- Interfaces live in the inner layers, implementations in the outer ones.
- In .NET both end up as `Domain / Application / Infrastructure / API`, so teams often use the names interchangeably.

## 2. Onion vs Clean: the actual difference

The difference is thin. It is mostly **how the application layer is organized** and **how strict the boundary is**.

Traditional ring view, with each ring mapped to our projects:

![Onion architecture](../images/21_onion-architecture.svg)

![Clean architecture](../images/21_clean-architecture.svg)

| | Onion | Clean |
|---|---|---|
| Application unit | **One service class**, many methods | **One handler (use case) per operation** |
| Controller depends on | `ICaseService` | A command or query sent through the mediator |
| Boundary | Often passes entities or shared models | Explicit request and response DTOs |
| Rings | Domain Model > Domain Services > Application Services > Infra/UI | Entities > Use Cases > Interface Adapters > Frameworks |

Onion: a service class with many methods.

```mermaid
flowchart LR
    C[CaseController] --> IS[ICaseService]
    subgraph APP[Application Services ring]
        IS
        S["CaseService<br/>CreateCase()<br/>GetCase()<br/>CloseCase()"]
    end
    IS -.implemented by.-> S
    subgraph DOM[Domain ring]# Onion vs Clean Architecture, and Hexagonal in Short

## 1. What both share

- Dependencies point **inward**; the domain depends on nothing.
- Interfaces live in the inner layers, implementations in the outer ones.
- In .NET both end up as `Domain / Application / Infrastructure / API`, so teams often use the names interchangeably.

## 2. Onion vs Clean: the actual difference

The difference is thin. It is mostly **how the application layer is organized** and **how strict the boundary is**.

| | Onion | Clean |
|---|---|---|ddddd
| Application unit | **One service class**, many methods | **One handler (use case) per operation** |
| Controller depends on | `ICaseService` | A command or query sent through the mediator |
| Boundary | Often passes entities or shared models | Explicit request and response DTOs |
| Rings | Domain Model > Domain Services > Application Services > Infra/UI | Entities > Use Cases > Interface Adapters > Frameworks |

Onion: a service class with many methods.

```mermaid
flowchart LR
    C[CaseController] --> IS[ICaseService]
    subgraph APP[Application Services ring]
        IS
        S["CaseService<br/>CreateCase()<br/>GetCase()<br/>CloseCase()"]
    end
    IS -.implemented by.-> S
    subgraph DOM[Domain ring]
        E[Case entity]
        R[ICaseRepository]
    end
    S --> E
    S --> R
    subgraph INF[Infrastructure ring]
        RI[CaseRepository EF]
    end
    RI -.implements.-> R
```

Clean: one handler per use case.

```mermaid
flowchart LR
    C[CaseController] -->|"CreateCaseCommand (DTO)"| M[MediatR]
    subgraph UC[Use Cases ring]
        H1[CreateCaseHandler]
        H2[GetCaseHandler]
        H3[CloseCaseHandler]
    end
    M --> H1
    subgraph ENT[Entities ring]
        E[Case entity]
        R[ICaseRepository]
    end
    H1 --> E
    H1 --> R
    H1 -->|"CaseDto (response)"| C
    subgraph ADP[Adapters / Frameworks ring]
        RI[CaseRepository EF]
    end
    RI -.implements.-> R
```

```csharp
// Onion: a service with several methods
public class CaseService : ICaseService
{
    public Task<CaseDto> CreateCase(CreateCaseRequest r) { ... }
    public Task<CaseDto> GetCase(Guid id) { ... }
    public Task CloseCase(Guid id) { ... }
}

// Clean: one class per use case
public class CreateCaseHandler : IRequestHandler<CreateCaseCommand, CaseDto>
{
    public Task<CaseDto> Handle(CreateCaseCommand cmd, CancellationToken ct) { ... }
}
```

One-liner: Onion says "domain at the center, layers around it". Clean says the same, but also puts use cases first and is stricter about boundary DTOs and the adapter ring.

Our repo uses MediatR handlers, so it is the **Clean** style.

## 3. Why `ICaseReadService` exists next to the handlers

`ICaseReadService` is not an Onion-style application service. It is a **read-side port**, the query counterpart of `IRepository`.

```mermaid
flowchart LR
    subgraph Write path
        CH[CreateCaseHandler] --> IR[IRepository / UnitOfWork]
        IR -.implemented by.-> R[Repository EF]
    end
    subgraph Read path
        QH[GetCaseByIdQueryHandler] --> IRS[ICaseReadService]
        IRS -.implemented by.-> RS[CaseReadService EF projection]
    end
```

- `EC.Application` cannot use `DbContext` directly (it does not reference EF Core), so the handler needs an interface for data access.
- The repository is the wrong tool for reads: it loads full `Case` aggregates with tracking.
- `CaseReadService` projects straight to the DTO with `AsNoTracking().Select(...)`:
  - no full entity load
  - no tracking
  - no mapping step (no AutoMapper), and the domain entity is never exposed to the client
- It is the CQRS split: commands go through the domain model and repositories, queries bypass the domain model.
- Only `CaseReadService` knows where data comes from, so it can move to a replica or search index without touching handlers.
- The handler is still the use case (caching, logic). The read service only does "give me this DTO".

## 4. Hexagonal Architecture (Ports and Adapters), the crux

**What:** Alistair Cockburn, 2005. The application core is isolated, and everything outside talks to it only through **ports** (interfaces) with **adapters** implementing them.

- **Inbound (driving)** adapters call the app: REST controller, message consumer, CLI.
- **Outbound (driven)** adapters are called by the app: SQL repository, RabbitMQ publisher, email sender.

```mermaid
flowchart LR
    subgraph Driving adapters
        A1[REST Controller]
        A2[MassTransit Consumer]
    end
    subgraph CORE[Application Core]
        P1[Inbound port: use case]
        D[Domain]
        P2[Outbound port: ICaseRepository]
    end
    subgraph Driven adapters
        B1[EF Repository]
        B2[RabbitMQ Publisher]
    end
    A1 --> P1
    A2 --> P1
    P1 --> D
    D --> P2
    P2 -.implemented by.-> B1
    P2 -.implemented by.-> B2
```

**Why:**
- The core does not care whether it is called by HTTP, a queue, or a batch job.
- It does not care whether data goes to SQL, Mongo, or a third-party API.
- Easy testing: plug fake adapters into the ports.
- Swapping an adapter does not touch the core.

**Relation to Onion and Clean:** same family. Hexagonal came first and describes the boundary as inside vs outside (ports and adapters). Onion and Clean describe the inside as rings.

**Best fit:** services with **many integrations on either side** (several entry points, several external systems that may change).

## 5. Which pattern for which real-world use case

Pick one style for the **inside** of a service, and one for **between** services.

| Use case | Pattern | Why |
|---|---|---|
| Internal admin or back-office CRUD app (employee master data, simple reports) | **Layered** | Little business logic, so extra layers are overhead |
| Banking, insurance, order pricing and discounts, claims processing (long-lived, complex rules) | **Clean / Onion + DDD** | Rules must be protected from framework and DB changes and be unit-testable |
| Payment service supporting Stripe, Razorpay and PayPal; notification service with email, SMS and push providers | **Hexagonal** | Many external systems behind ports; adding a provider means adding one adapter |
| One service reachable by HTTP, a queue and a nightly batch (for example, order import) | **Hexagonal** | Many inbound adapters, one core |
| E-commerce catalog or product API with many independent features, small team | **Vertical Slice** (+ CQRS) | Each feature is self-contained; less cross-layer ceremony |
| A growing product with one team, not ready for many deployments | **Modular Monolith** | Strict module boundaries, one deployment, can split later |
| Amazon-style: many teams, independent scaling and releases | **Microservices** | Each team owns its service and data |
| Order placed > inventory > shipping > notification | **Event-Driven** | Loose coupling; services react to events (RabbitMQ, outbox) |
| Read-heavy product page and write-heavy order flow with different needs | **CQRS** | Separate read and write models, scale each separately |

## 6. Where our repo sits

- Inside each service: Clean (MediatR handlers, `ICaseReadService` as the read port), with Hexagonal-style ports for the repository and messaging.
- Between services: Microservices + Event-Driven (RabbitMQ, MassTransit, outbox).

        E[Case entity]
        R[ICaseRepository]
    end
    S --> E
    S --> R
    subgraph INF[Infrastructure ring]
        RI[CaseRepository EF]
    end
    RI -.implements.-> R
```

Clean: one handler per use case.

```mermaid
flowchart LR
    C[CaseController] -->|"CreateCaseCommand (DTO)"| M[MediatR]
    subgraph UC[Use Cases ring]
        H1[CreateCaseHandler]
        H2[GetCaseHandler]
        H3[CloseCaseHandler]
    end
    M --> H1
    subgraph ENT[Entities ring]
        E[Case entity]
        R[ICaseRepository]
    end
    H1 --> E
    H1 --> R
    H1 -->|"CaseDto (response)"| C
    subgraph ADP[Adapters / Frameworks ring]
        RI[CaseRepository EF]
    end
    RI -.implements.-> R
```

```csharp
// Onion: a service with several methods
public class CaseService : ICaseService
{
    public Task<CaseDto> CreateCase(CreateCaseRequest r) { ... }
    public Task<CaseDto> GetCase(Guid id) { ... }
    public Task CloseCase(Guid id) { ... }
}

// Clean: one class per use case
public class CreateCaseHandler : IRequestHandler<CreateCaseCommand, CaseDto>
{
    public Task<CaseDto> Handle(CreateCaseCommand cmd, CancellationToken ct) { ... }
}
```

One-liner: Onion says "domain at the center, layers around it". Clean says the same, but also puts use cases first and is stricter about boundary DTOs and the adapter ring.

Our repo uses MediatR handlers, so it is the **Clean** style.

## 3. Why `ICaseReadService` exists next to the handlers

`ICaseReadService` is not an Onion-style application service. It is a **read-side port**, the query counterpart of `IRepository`.

```mermaid
flowchart LR
    subgraph Write path
        CH[CreateCaseHandler] --> IR[IRepository / UnitOfWork]
        IR -.implemented by.-> R[Repository EF]
    end
    subgraph Read path
        QH[GetCaseByIdQueryHandler] --> IRS[ICaseReadService]
        IRS -.implemented by.-> RS[CaseReadService EF projection]
    end
```

- `EC.Application` cannot use `DbContext` directly (it does not reference EF Core), so the handler needs an interface for data access.
- The repository is the wrong tool for reads: it loads full `Case` aggregates with tracking.
- `CaseReadService` projects straight to the DTO with `AsNoTracking().Select(...)`:
  - no full entity load
  - no tracking
  - no mapping step (no AutoMapper), and the domain entity is never exposed to the client
- It is the CQRS split: commands go through the domain model and repositories, queries bypass the domain model.
- Only `CaseReadService` knows where data comes from, so it can move to a replica or search index without touching handlers.
- The handler is still the use case (caching, logic). The read service only does "give me this DTO".

## 4. Hexagonal Architecture (Ports and Adapters), the crux

**What:** Alistair Cockburn, 2005. The application core is isolated, and everything outside talks to it only through **ports** (interfaces) with **adapters** implementing them.

- **Inbound (driving)** adapters call the app: REST controller, message consumer, CLI.
- **Outbound (driven)** adapters are called by the app: SQL repository, RabbitMQ publisher, email sender.

```mermaid
flowchart LR
    subgraph Driving adapters
        A1[REST Controller]
        A2[MassTransit Consumer]
    end
    subgraph CORE[Application Core]
        P1[Inbound port: use case]
        D[Domain]
        P2[Outbound port: ICaseRepository]
    end
    subgraph Driven adapters
        B1[EF Repository]
        B2[RabbitMQ Publisher]
    end
    A1 --> P1
    A2 --> P1
    P1 --> D
    D --> P2
    P2 -.implemented by.-> B1
    P2 -.implemented by.-> B2
```

**Why:**
- The core does not care whether it is called by HTTP, a queue, or a batch job.
- It does not care whether data goes to SQL, Mongo, or a third-party API.
- Easy testing: plug fake adapters into the ports.
- Swapping an adapter does not touch the core.

**Relation to Onion and Clean:** same family. Hexagonal came first and describes the boundary as inside vs outside (ports and adapters). Onion and Clean describe the inside as rings.

**Best fit:** services with **many integrations on either side** (several entry points, several external systems that may change).

## 5. Which pattern for which real-world use case

Pick one style for the **inside** of a service, and one for **between** services.

| Use case | Pattern | Why |
|---|---|---|
| Internal admin or back-office CRUD app (employee master data, simple reports) | **Layered** | Little business logic, so extra layers are overhead |
| Banking, insurance, order pricing and discounts, claims processing (long-lived, complex rules) | **Clean / Onion + DDD** | Rules must be protected from framework and DB changes and be unit-testable |
| Payment service supporting Stripe, Razorpay and PayPal; notification service with email, SMS and push providers | **Hexagonal** | Many external systems behind ports; adding a provider means adding one adapter |
| One service reachable by HTTP, a queue and a nightly batch (for example, order import) | **Hexagonal** | Many inbound adapters, one core |
| E-commerce catalog or product API with many independent features, small team | **Vertical Slice** (+ CQRS) | Each feature is self-contained; less cross-layer ceremony |
| A growing product with one team, not ready for many deployments | **Modular Monolith** | Strict module boundaries, one deployment, can split later |
| Amazon-style: many teams, independent scaling and releases | **Microservices** | Each team owns its service and data |
| Order placed > inventory > shipping > notification | **Event-Driven** | Loose coupling; services react to events (RabbitMQ, outbox) |
| Read-heavy product page and write-heavy order flow with different needs | **CQRS** | Separate read and write models, scale each separately |

## 6. Where our repo sits

- Inside each service: Clean (MediatR handlers, `ICaseReadService` as the read port), with Hexagonal-style ports for the repository and messaging.
- Between services: Microservices + Event-Driven (RabbitMQ, MassTransit, outbox).
