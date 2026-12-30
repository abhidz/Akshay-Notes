# 26. Architecture: Onion, Clean, Hexagonal: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 26)
Notes: [21_Onion-vs-Clean-Hexagonal](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md)
Related notes used below: [CQRS](../../10_Architecture-And-Distributed-Theory/6_CQRS.md), [CQRS with MediatR examples](../../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md), [Domain events](../../07_Messaging/4_Domain-Events.md), [Outbox](../../07_Messaging/2_Outbox-Pattern.md), [Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md), [API Gateway](../../04_APIs-And-Realtime/13_ApiGateway.md), [Roadmap: remaining topics](../../00_Roadmap/01_Remaining-Part.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and real code in this repo.

**Honest state of your repo (verified from the `.csproj` files and code):**
- Real: layered solution `EC.Domain`, `EC.Application`, `EC.Persistance`, `EC.Api`, plus `EC.Message` for shared event contracts. Project references enforce direction at compile time. `Application` does not reference EF Core. Handlers and the read service are `internal`. CQRS read side through `ICaseReadService`. Domain events, outbox, MediatR pipeline behavior.
- Leaks you should know and say first, before an interviewer finds them: `EC.Domain` references MediatR (`BaseDomainEvent : INotification`). `EC.Application` references MassTransit (a handler uses `IPublishEndpoint`) and AutoMapper. `EC.Infrastructure` is an empty stub (`Class1.cs`) while infrastructure code sits in `EC.Persistance`. `Case` has public setters, so it is closer to anemic than rich. There are no architecture tests. There are no ADR files yet (your roadmap lists "write 3 ADRs" as not done).
- Your note file `21_Onion-vs-Clean-Hexagonal.md` currently has duplicated sections in the middle (a paste problem). Worth cleaning before you revise from it. I did not edit it.

---

## 1. 🔥 Explain the dependency rule and show how your solution enforces it (not just folders).

**Say it:**
"The dependency rule says source code dependencies point inward only. The domain depends on nothing. The application layer depends on the domain. Infrastructure and the API depend on the application, never the reverse. The inner layer defines an interface, the outer layer implements it, so the business rules never know about EF Core, RabbitMQ or HTTP. Folders do not enforce this, because anyone can add a using. I enforce it with the compiler and with tests. First, project references: `EC.Domain` references no other project. `EC.Application` references Domain and Message, and not EF Core, so a handler physically cannot use `DbContext`. `EC.Persistance` references Application and Domain and implements the ports, like `ICaseReadService` and `IRepository`. `EC.Api` is the composition root that wires them together. Second, `internal` on handlers and implementations, so outer layers only see the abstractions. Third, I would add architecture tests, with NetArchTest or ArchUnitNET, that fail the build if Domain references Application, or Application references Persistance. And I will be honest about two leaks in my POC: the Domain references MediatR for its event marker, and Application references MassTransit for publishing. For a small project I accepted it. For a large one I would put my own `IDomainEvent` and `IEventPublisher` ports in the inner layers and keep those packages outside."

**Why it's true:**
- Three levels of enforcement, from weak to strong: folders and namespaces (convention only), project references (compile time), architecture tests plus analyzers (CI gate). Use all three.
- The port lives in the inner layer: `ICaseReadService` is declared in `EC.Application`, implemented in `EC.Persistance`. `IRepository<T>` and `IUnitOfWork` are declared in `EC.Domain`, implemented in `EC.Persistance`. Direction of the arrow in source code is inward, even though at runtime the call goes outward. That is dependency inversion.
- DI registration is the only place that knows both sides (`AddEcPersistanceServices` registers `ICaseReadService` to `CaseReadService`).
- Leaks cost: a Domain that references MediatR cannot be reused without it and you cannot upgrade MediatR without touching the core. Real impact is small, but the principle is the interview point.
- Architecture test example with NetArchTest: check that types in `EC.Domain` do not depend on `EC.Application`, `EC.Persistance`, or `Microsoft.EntityFrameworkCore`.

```csharp
// Architecture test (NetArchTest.Rules)
[Fact]
public void Application_must_not_depend_on_infrastructure()
{
    var result = Types.InAssembly(typeof(ApplicationMarker).Assembly)
        .ShouldNot().HaveDependencyOnAny("EC.Persistance", "Microsoft.EntityFrameworkCore")
        .GetResult();

    Assert.True(result.IsSuccessful, string.Join(", ", result.FailingTypeNames ?? []));
}
```

```xml
<!-- EC.Application.csproj: no EF Core reference, so DbContext is not even visible -->
<ProjectReference Include="..\EC.Domain\EC.Domain.csproj" />
<ProjectReference Include="..\EC.Message\EC.Message.csproj" />
```

**Trap:** *"The API project references Persistance. Is that a violation?"* → "No, that is the composition root. It must see everything to register the services. The rule is about business code: controllers and handlers should use the abstractions only."

**More:** [21_Onion-vs-Clean-Hexagonal.md, sections 1 and 3](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md). Code: [EC.Application.csproj](../../../../CoreApplication/EC.Application/EC.Application.csproj), [EC.Domain.csproj](../../../../CoreApplication/EC.Domain/EC.Domain.csproj), [EC.Persistance.csproj](../../../../CoreApplication/EC.Persistance/EC.Persistance.csproj), [ICaseReadService.cs](../../../../CoreApplication/EC.Application/Case/Get/ICaseReadService.cs) (port in Application), [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (`internal sealed` adapter), [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (the wiring), [BaseEntity.cs](../../../../CoreApplication/EC.Domain/BaseEntity.cs) and [BaseDomainEvent.cs](../../../../CoreApplication/EC.Domain/Events/BaseDomainEvent.cs) (the MediatR leak).

---

## 2. Clean vs onion vs hexagonal: what is actually different?

**Say it:**
"They are the same idea with different drawings. All three say: keep the business core independent of frameworks, databases and delivery mechanisms, and make dependencies point inward. Hexagonal, from Alistair Cockburn, describes the boundary: the core has ports, which are interfaces, and adapters on both sides. Driving adapters such as a controller or a message consumer call in. Driven adapters such as the SQL repository or the email sender are called by the core. Onion, from Jeffrey Palermo, describes the inside as rings: domain model, domain services, application services, then infrastructure and UI outside. Clean, from Robert Martin, is the same rings with entities, use cases, interface adapters and frameworks, and in practice it makes the use case the main unit, one handler per operation, with explicit request and response models. In .NET they all end up as Domain, Application, Infrastructure, API. The practical differences are small: Onion usually has an application service class with many methods, Clean has one handler per use case, and Hexagonal is the best vocabulary when a service has many integrations on both sides, like a payment service with several providers. My repo is Clean in style, with MediatR handlers, and uses hexagonal vocabulary for ports like the read service."

**Why it's true:**
- Choose by problem, not by name: complex long-lived rules (banking, claims) get Clean or Onion with DDD. Many external systems (payment providers, notification channels) get Hexagonal vocabulary. Small CRUD gets plain layers or vertical slices.
- Interview pitfall: reciting book names. Say what changes in code: where the interfaces live, who depends on whom, how use cases are structured, how you test.
- Testing benefit that is common to all three: swap adapters for fakes at the ports, and unit test the core with no database.
- Cost common to all three: more projects, more mapping, more indirection. Worth it only when the rules or the integrations are complex.

| | Hexagonal | Onion | Clean |
| --- | --- | --- | --- |
| Focus | Boundary: ports and adapters | Rings, domain at the centre | Rings plus use cases first |
| Application unit | Use case behind an inbound port | Service class with methods | One handler per use case |
| Vocabulary | Driving and driven adapters | Domain model, domain services | Entities, use cases, adapters |

**Trap:** *"So which one do you use?"* → "Clean for the inside of a service, hexagonal thinking for the edges, and I pick the amount of ceremony by how complex the domain is, not by the pattern name."

**More:** [21_Onion-vs-Clean-Hexagonal.md, sections 2, 4 and 5](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) (comparison table, "which pattern for which use case"). Code: [CaseCreateCommandHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs) (Clean: one handler per use case), [CaseController.cs](../../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs) (driving adapter that only sends commands), [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs) (outbound call to the bus).

---

## 3. Is a repository on top of EF Core useful or an anti-pattern? Argue both sides.

**Say it:**
"Both sides have a point. Against: `DbContext` already is a unit of work and `DbSet` already is a repository. Wrapping them in a generic `IRepository<T>` with `GetById`, `Add`, `Update` adds a layer that mostly forwards calls, hides EF features like `Include`, projections and `AsNoTracking`, and tends to grow methods like `GetByStatusWithCustomersAndNotes`. The claim 'it lets me swap the ORM' almost never happens. For: in Clean architecture the application layer must not reference EF Core, so it needs some abstraction for data access, and a repository per aggregate root expresses 'load and save this aggregate' in domain language, and makes handler unit tests easy. My position: use a repository for the write side, per aggregate root, with a small intention-revealing interface. For the read side, do not use repositories. Use a dedicated read service that projects straight to DTOs with `AsNoTracking().Select(...)`. That is what I did: commands go through `IRepository` and `IUnitOfWork`, queries go through `ICaseReadService`. And the honest weakness of my POC is that the generic `IRepository<T>` is thin, which is exactly the anti-pattern critics describe. If I started again, I would either drop it and let the Persistence-implemented ports be specific, or keep it only for aggregates."

**Why it's true:**
- Generic repository problems: leaky `IQueryable` exposure (queries escape to the application layer), N+1 from hidden lazy loading, no way to express projections, and a method explosion when each screen needs a different load.
- Good repository: one per aggregate root, methods named in business terms (`GetOpenCasesForCustomerAsync`), returns aggregates, never `IQueryable`.
- Testing: with a repository you mock the interface. Without it you test against a real database with Testcontainers or SQLite, and many teams now prefer that, because mocks do not catch query bugs. The in-memory EF provider is not a good substitute for SQL Server behavior.
- A real smell in the POC: the generic `Repository<T>.GetByIdAsync` contains `if (entity is Case c)` to load `CaseType`. A "generic" repository that knows about one entity is the leak critics point to. A per-aggregate `ICaseRepository` would remove that special case.
- Specification pattern is an option when queries vary, but it adds complexity.
- Unit of work: `DbContext.SaveChangesAsync` is the transaction boundary. The `IUnitOfWork` here only exposes `SaveChangesAsync`, which is a thin wrapper that keeps EF out of `Application`.
- Domain events and the outbox ride on `SaveChanges` here: an interceptor publishes domain events before the save, and the MassTransit EF outbox stores messages in the same transaction.

```csharp
// Thin generic repository: the critics' target (current repo)
public interface IRepository<TEntity> where TEntity : BaseEntity
{
    Task<TEntity> GetByIdAsync(object id);
    Task<TEntity> AddAsync(TEntity entity);
    // ...
}

// Intention-revealing alternative
public interface ICaseRepository
{
    Task<Case?> GetAsync(Guid id, CancellationToken ct);
    void Add(Case aggregate);
}

// Read side: no repository, project to DTOs
_db.Cases.AsNoTracking().Where(c => c.Id == id)
    .Select(c => new GetCaseQueryResponse { Id = c.Id, Name = c.Name }).FirstOrDefaultAsync(ct);
```

**Trap:** *"Your repository methods have no `CancellationToken`. Is that a problem?"* → "Yes, and it is in my POC: `IRepository<T>` methods do not take one, while the unit of work does. I would add it to every async port so cancellation reaches the database."

**More:** [21_Onion-vs-Clean-Hexagonal.md, section 3](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) (why a read service exists next to the repository), [6_CQRS.md](../../10_Architecture-And-Distributed-Theory/6_CQRS.md). Code: [IRepository.cs](../../../../CoreApplication/EC.Domain/Repositories/IRepository.cs), [IUnitOfWork.cs](../../../../CoreApplication/EC.Domain/Repositories/IUnitOfWork.cs), [Repository.cs](../../../../CoreApplication/EC.Persistance/Repository.cs), [UnitOfWork.cs](../../../../CoreApplication/EC.Persistance/UnitOfWork.cs), [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs), [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs).

---

## 4. Where do business rules live: domain entities, domain services, or application handlers?

**Say it:**
"I put each rule where the data it needs lives. Rules about one aggregate's own state, like 'a closed case cannot be reopened' or 'the amount cannot be negative', live in the entity or aggregate, in methods that protect invariants. Rules that involve several aggregates or an outside policy, like 'check whether this customer is allowed this case type given other open cases', go into a domain service, which is a stateless class in the domain layer that depends only on domain types and ports. Application handlers orchestrate: load the aggregate, call its methods, save, publish events, and handle cross-cutting things like authorization, transactions, caching and mapping. A handler should read like a short script. If a handler has a lot of `if` statements about business states, the rule has leaked out of the domain, and the domain model has become anemic. Validation of shape, like required fields and lengths, lives at the edge, in the request validator. Business validation, like 'is this allowed in this state', lives in the domain."

**Why it's true:**
- Test of correctness: can I unit test the rule with no database, no DI container and no mocks? If yes, it is in the right place.
- Invariants must hold for every caller, not only through one handler. If the rule lives in a handler, a second handler or a consumer can break it.
- Handler duties: authorization, load, call domain, save, side effects through ports. Cross-cutting concerns go in pipeline behaviors (validation, logging, caching). This repo has a caching behavior as an example.
- Race conditions need the database: uniqueness and stock rules also need a constraint or `rowversion`, since a domain check in memory cannot see other requests.
- Domain events express "something happened" from inside the aggregate. In this repo, `Case`'s constructor raises `CaseCreatedDomainEvent`, and a handler turns it into an integration event.

```csharp
// Rule inside the aggregate: cannot be bypassed
public void Close(string reason)
{
    if (Status == CaseStatus.Closed) throw new DomainException("Case is already closed.");
    if (string.IsNullOrWhiteSpace(reason)) throw new DomainException("A reason is required.");
    Status = CaseStatus.Closed;
    AddDomainEvent(new CaseClosedDomainEvent(Id));
}

// Handler orchestrates only
public async Task Handle(CloseCaseCommand cmd, CancellationToken ct)
{
    var c = await _repo.GetAsync(cmd.Id, ct) ?? throw new NotFoundException();
    c.Close(cmd.Reason);
    await _uow.SaveChangesAsync(ct);
}
```

**Trap:** *"Where does 'user can only close their own case' go?"* → "That is authorization, not a domain invariant. It is checked in the application layer or in an authorization policy, before the domain method runs."

**More:** [21_Onion-vs-Clean-Hexagonal.md, section 5](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md), [4_Domain-Events.md](../../07_Messaging/4_Domain-Events.md), [6_CQRS-MediatR-Examples.md](../../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md). Code: [Case.cs](../../../../CoreApplication/EC.Domain/Case.cs) (constructor creates the aggregate and raises the event), [CaseAggregate.cs](../../../../CoreApplication/EC.Domain/AggeigateRoot/CaseAggregate.cs) (factory `Create`), [CaseCreateCommandHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs) (thin orchestration), [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) (cross-cutting behavior).

---

## 5. Anemic vs rich domain model: which have you used and why?

**Say it:**
"An anemic model is entities that are just property bags with getters and setters, and all the logic sits in service classes. A rich model puts behavior and invariants inside the entity: private setters, methods that change state, and a constructor or factory that cannot create an invalid object. Anemic is fine and faster for CRUD, reporting and integration code where there are few rules. Rich pays off where rules are complex and change often, like case management, pricing or claims, because the rules are in one place, testable without infrastructure, and cannot be bypassed. In my POC I built a hybrid and I would say so: the `Case` has a private constructor for EF, an internal constructor, a factory through `CaseAggregate.Create`, and it raises a domain event on creation, which is the rich direction. But it still has public setters on `Name` and `CaseType`, and no behavior methods yet, so it is closer to anemic. In production work I choose per bounded context: rich where the domain is the competitive part, anemic where it is plumbing. The mistake is applying a rich model everywhere, or putting all rules in services by habit."

**Why it's true:**
- Signs of anemic: services named `CaseManager` with 30 methods, entities with public setters, rules repeated in several handlers.
- Signs of rich: state changes happen through named methods, the aggregate root guards a consistency boundary, value objects replace primitives (`Money`, `Address`), and the constructor validates.
- EF Core supports rich models: private setters, private constructors, backing fields, owned types (the repo maps `Address` as an owned type), value converters.
- Cost of rich: more design effort, mapping care, and the team must understand DDD. Cost of anemic: scattered rules and bugs when a new code path forgets one.
- Do not claim DDD mastery from a POC. Say what you built and what you would tighten.

```csharp
// Current style in the repo: internal ctor + factory, but public setters remain
public class Case : BaseEntity
{
    private Case() { }                                               // for EF
    internal Case(string name, CaseTypeEnum caseType, string city) { /* sets state, raises event */ }
    public string Name { get; set; } = null!;                        // would become { get; private set; }
}

// Direction I would take it
public string Name { get; private set; } = null!;
public void Rename(string name)
{
    if (string.IsNullOrWhiteSpace(name) || name.Length > 200) throw new DomainException("Invalid name.");
    Name = name;
}
```

**Trap:** *"Does a rich model mean no application services?"* → "No. The application layer still orchestrates, handles transactions and calls ports. The domain holds the rules, not the plumbing."

**More:** [4_Domain-Events.md](../../07_Messaging/4_Domain-Events.md), [6_CQRS-MediatR-Examples.md](../../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md). Code: [Case.cs](../../../../CoreApplication/EC.Domain/Case.cs), [CaseAggregate.cs](../../../../CoreApplication/EC.Domain/AggeigateRoot/CaseAggregate.cs), [EcDbContext.cs](../../../../CoreApplication/EC.Persistance/EcDbContext.cs) (`OwnsOne` for the address value object).

---

## 6. 🔥 Monolith vs microservices: your team has 12 engineers. What do you recommend and what triggers a split?

**Say it:**
"For 12 engineers I recommend a modular monolith, one deployable with strong internal module boundaries, and I split a service out only when a real trigger appears. Microservices solve organizational and scaling problems, and they cost a lot: network failures, distributed transactions, eventual consistency, versioned contracts, observability, deployment pipelines per service. A team of 12 can rarely afford that tax and still move fast. The triggers to split: a module needs to scale on a different curve from the rest, like search or notifications. Different release cadence or team ownership that blocks others. Different technology or compliance needs, like isolating payment data. A fault that must not take down the rest, so I need real isolation. Or the deploy of the monolith has become a bottleneck because of coordination between teams. I watch for the distributed monolith smell, which is the worst of both: services that must be deployed together, share a database, or call each other synchronously in long chains. Before splitting I make sure the seam is clean, with its own data, an owner, and an event or API contract."

**Why it's true:**
- Conway's law: services follow team boundaries. 12 engineers is two or three teams, not 12 services.
- Rough heuristic: if you cannot name who owns it, who is on call, and how it deploys alone, you are not ready to split it.
- Cost list for each service: pipeline, dashboards, alerts, on-call, contract testing, security, cost of idle instances.
- Modular monolith benefits: in-process calls, one transaction when needed, simple local debugging, and later extraction of a module along existing boundaries.
- Evidence from the repo, honestly: the learning project uses several services (Case API, Notification, Screening, Onboarding, Investigation, Sales) with RabbitMQ and the outbox. It is built to learn those patterns, not because a 12-person team needs it. Say that clearly in the interview: "I built the distributed version to learn the failure modes, and in a real team of this size I would start modular."
- Where microservices already fit in the repo's design: notification and screening are asynchronous reactions to a case event, which are natural candidates because they tolerate eventual consistency.

| Signal | Action |
| --- | --- |
| One module needs 10x the instances | Extract it |
| Teams block each other on releases | Split by team ownership |
| Shared DB tables across "services" | Not microservices yet: fix boundaries first |
| 12 engineers, one product, early stage | Modular monolith |

**Trap:** *"Netflix and Amazon use microservices. Why not you?"* → "They have thousands of engineers and the platform teams to carry the cost. Their problem is coordination at scale. Ours is speed with a small team."

**More:** [21_Onion-vs-Clean-Hexagonal.md, sections 5 and 6](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) (table: modular monolith vs microservices vs event-driven), [14_2PC-vs-Saga.md](../../07_Messaging/14_2PC-vs-Saga.md) (the price of distributed transactions), [Roadmap: Monolith vs microservices, ADR](../../00_Roadmap/01_Remaining-Part.md). Code (real services in the repo): [CoreApplication](../../../../CoreApplication/README.md), [NotificationService Program.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Program.cs), [ScreeningService Program.cs](../../../../ScreeningService/EC.ScreeningService/EC.ScreeningService/Program.cs), [Onboarding saga: OnboardingStateMachine.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMachine.cs).

---

## 7. How do you split a monolith without a big-bang rewrite (strangler fig)?

**Say it:**
"I use the strangler fig pattern: put a facade in front of the monolith, then move one capability at a time behind it, and the old code shrinks until it can be deleted. Step one, a routing layer, such as an API gateway or reverse proxy like YARP, in front of everything. At first all traffic goes to the monolith. Step two, pick a seam with a clear boundary and low coupling, ideally a read-heavy or edge capability, like notifications or search, not the core ledger. Step three, build the new service, run it in shadow or dark mode, compare results, then move a small slice of traffic with a feature flag or a routing rule, for example 5 percent, then 50, then all. Step four, handle data: the new service gets its own data, kept in sync with events or change data capture during the move, and the monolith stops writing to those tables. Step five, remove the old code and the old route. Every step is reversible, because I can route back. I measure with the same metrics before and after: error rate, latency, and business counts."

**Why it's true:**
- The hard part is data, not code. A shared database between old and new is a temporary state with a deadline. Use the outbox or CDC to publish changes, and an anti-corruption layer so the new model is not polluted by the legacy model.
- Pick seams by change frequency and coupling. Draw the dependency graph, and look for modules with few inbound calls.
- Parallel run: send the request to both, return the old answer, and compare asynchronously. Differences are bugs found before users see them.
- Rollback must be one config change, not a deploy.
- Do not start with the biggest, most tangled module. Start with one that proves the pipeline, observability and contract workflow.
- Keep shipping features meanwhile. A big-bang rewrite stops the business for months and often fails.
- In this repo the gateway already plays the facade role: YARP routes from configuration, and the notes record that nginx was replaced by YARP. A new route to a new service is one config entry.

```json
// YARP: route /notifications to the new service, everything else to the monolith (weights for gradual rollout)
"Routes": {
  "notifications": { "ClusterId": "notification-svc", "Match": { "Path": "/notifications/{**rest}" } },
  "default":       { "ClusterId": "monolith",         "Match": { "Path": "{**catch-all}" }, "Order": 100 }
}
```

**Trap:** *"The new service and the monolith both need the customer table. Now what?"* → "One owns it. The other either calls the owner's API, or keeps a read-only copy fed by events. Two writers to one table means I have not split yet."

**More:** [13_ApiGateway.md](../../04_APIs-And-Realtime/13_ApiGateway.md), [3_Nginx-LoadBalancer-Proxy.md](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md), [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md). Code: [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) (YARP with routes and clusters from config), [CoreApplication nginx.conf](../../../../CoreApplication/nginx.conf) (the earlier proxy).

---

## 8. Modular monolith: how do you stop modules from reaching into each other's tables?

**Say it:**
"A rule on paper will be broken within a month, so I enforce it in three layers. Code: each module is its own set of projects, exposes a small public contract, and keeps everything else `internal`. Other modules can only reference the contract project, never the module's domain or persistence. Data: each module owns its tables, ideally in its own database schema and its own `DbContext`, with its own migrations. The module's database login gets permissions only on its own schema, so a cross-schema query fails at the database, not only in review. Tests: architecture tests fail the build if a module references another module's internals or its `DbContext`. For talking between modules, I use either a synchronous in-process interface from the contract project, like `ICustomerLookup`, or integration events through an in-memory or outbox-based bus. No joins across module tables. If a screen needs data from two modules, I compose it in a query layer through the contracts, or keep a small read model that is updated by events. That also makes extraction to a service later a mechanical step, because the seams already exist."

**Why it's true:**
- Foreign keys across modules are the usual sneaky coupling. Replace them with ids and eventual checks.
- Each module with its own `DbContext` and schema: `modelBuilder.HasDefaultSchema("cases")`. Migrations history table per module so they evolve separately.
- Shared kernel: keep it tiny (ids, money, base types). A big shared library is a distributed monolith inside one process.
- Transactions across modules are a smell: if two modules need one atomic change, the boundary is probably wrong, or use an outbox with eventual consistency.
- Honest repo note: the POC has one `EcDbContext` with `Customers`, `Cases` and the outbox tables, so it is not modular in this sense. It has the layering, and the services (Notification, Screening, Onboarding) have their own contexts and databases, which is the stronger form of the same idea.

```csharp
// Module-owned schema and context
public class CasesDbContext : DbContext
{
    protected override void OnModelCreating(ModelBuilder b)
    {
        b.HasDefaultSchema("cases");
        b.ApplyConfigurationsFromAssembly(typeof(CasesDbContext).Assembly);
    }
}

// Contract project: the only thing other modules may reference
public interface ICaseLookup { Task<CaseSummary?> FindAsync(Guid id, CancellationToken ct); }
internal sealed class CaseLookup(CasesDbContext db) : ICaseLookup { /* ... */ }
```

```sql
-- Each module login can touch only its own schema
CREATE USER cases_app FOR LOGIN cases_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON SCHEMA::cases TO cases_app;
DENY  SELECT ON SCHEMA::customers TO cases_app;
```

**Trap:** *"Reporting needs a join across three modules. Do you break the rule?"* → "No. Reporting reads from a separate read model or warehouse fed by events. A reporting database may read everything, but it is read-only and not in the transactional path."

**More:** [21_Onion-vs-Clean-Hexagonal.md, section 5](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) ("Modular Monolith: strict module boundaries, one deployment, can split later"), [15_Multi-Tenancy.md](../../02_Database/15_Multi-Tenancy.md) (schema-level isolation ideas). Code: [EcDbContext.cs](../../../../CoreApplication/EC.Persistance/EcDbContext.cs) (single context today), [NotificationDbContext.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/NotificationDbContext.cs) and [OnboardingDbContext.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingDbContext.cs) (one context per service).

---

## 9. 🧠 Clean architecture added 6 layers to a CRUD app and the team is slow. Is it wrong? What do you change?

**Say it:**
"It is not that Clean architecture is wrong, it is that I applied it where there is no complexity to protect. The layers pay for themselves when business rules are rich, long-lived and must be tested apart from the framework. For plain CRUD, six layers means every field change touches six files, lots of mapping between near-identical models, and slow onboarding, with no benefit. So I would change it step by step, not rewrite. First measure: how many files does a small change touch, and how long does a simple feature take. Then reduce ceremony: merge layers that only forward calls, remove repository wrappers that add nothing, drop the mapping step for simple reads and project straight to DTOs, and move from layer folders to vertical slices, where each feature has its request, handler, validator and endpoint together. Keep the boundaries that matter: the domain stays free of infrastructure where rules exist, and the project reference direction stays. Use full Clean treatment only for the core subdomain, and plain endpoints with EF for the supporting CRUD parts. Agree the rule as a team and record it in an ADR, so the next person does not add a layer by habit."

**Why it's true:**
- Architecture should match the complexity of the domain, per bounded context. Different parts of one system can use different styles.
- Symptoms of over-engineering: pass-through services, one-implementation interfaces that never get a second one, mappers that copy field to field, handlers that only call a repository method.
- Vertical slice architecture groups by feature, uses MediatR or minimal APIs, and lets each slice choose its own data access: EF directly for simple, domain model for complex.
- Keep what is cheap and valuable: separation of read and write for performance (as the repo's `ICaseReadService` does), dependency direction, and a testable core.
- Do not swing to the opposite: no structure at all in a 3-year product leads to a big ball of mud. The aim is the least structure that keeps change cheap.
- In your repo, the Customer create and get handlers are simple. The Case path with domain events and outbox is where layering earns its place. That contrast is a good example to quote.

```csharp
// Vertical slice for a simple CRUD feature: one file, no repository, no mapper
public static class GetCustomer
{
    public record Query(Guid Id) : IRequest<Response?>;
    public record Response(Guid Id, string Name);

    internal sealed class Handler(EcDbContext db) : IRequestHandler<Query, Response?>
    {
        public Task<Response?> Handle(Query q, CancellationToken ct) =>
            db.Customers.AsNoTracking().Where(c => c.Id == q.Id)
              .Select(c => new Response(c.Id, c.Name)).FirstOrDefaultAsync(ct);
    }
}
```

**Trap:** *"If you remove layers, don't you lose testability?"* → "Not if I test the slice end to end against a real SQL Server in a container. For CRUD that gives better confidence than mocks of thin layers."

**More:** [21_Onion-vs-Clean-Hexagonal.md, section 5](../../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) (Layered for back-office CRUD, Vertical Slice for many independent features, Clean plus DDD for complex rules), [6_CQRS.md](../../10_Architecture-And-Distributed-Theory/6_CQRS.md). Code: [GetCaseByIdQueryHandler.cs](../../../../CoreApplication/EC.Application/Case/Get/GetCaseByIdQueryHandler.cs) and [CreateCustomerHandler.cs](../../../../CoreApplication/EC.Application/Customer/Create/CreateCustomerHandler.cs) (compare a simple handler with the case flow), [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (the projection style a slice would use directly).

---

## 10. How do you record and communicate an architecture decision (ADR)?

**Say it:**
"I write an ADR, an architecture decision record: a short markdown file, one decision per file, stored in the repo next to the code, in a `docs/adr` folder, numbered and never edited after acceptance, only superseded by a new ADR. It has a fixed shape: title, status (proposed, accepted, superseded), context, the options I considered, the decision, and the consequences, both good and bad. The point is to record why, including what we rejected and the trade-offs we accepted, so that in a year, a new engineer or the same team does not re-argue it blindly or reverse it by accident. The process: the author drafts it, it goes through a pull request like code, so the people affected review and comment, we decide, mark it accepted, and link it from the README and from the related code or ticket. I keep them short, one page, and I write one for decisions that are costly to reverse: database choice, messaging, service split, auth model, a major library. I do not write ADRs for small things."

**Why it's true:**
- Decisions are made with limited information. An ADR records that information, so later changes can be judged against the context at that time.
- Immutable log: if the context changes, add a new ADR that supersedes the old one, and keep the history. That avoids rewriting the past.
- Include rejected options and why. That is the most valuable part, because it stops "why didn't you use X" loops.
- Include consequences and a review trigger, like "revisit if volume exceeds 50 million rows". This turns a decision into a measurable bet.
- Lightweight formats: MADR or Michael Nygard's template. Tools like `adr-tools` help, but a plain folder is enough.
- Communication: PR review, a short walkthrough in the engineering meeting for large ones, and a link in the onboarding doc.
- Honest repo note: the repo has no ADR files yet, and the roadmap lists "write 3 ADRs for Case Management" as a to-do. Good candidates from your own work: why the outbox pattern, why YARP over nginx, why BFF for the SPA login, why bounded channel vs RabbitMQ.

```markdown
# ADR-0007: Use the transactional outbox for publishing case events

Status: Accepted (2026-11)
Context: Saving a case and publishing CaseCreated to RabbitMQ are two systems. A crash between them loses or duplicates events.
Options: (1) publish after save, (2) 2PC, (3) transactional outbox, (4) CDC.
Decision: MassTransit EF outbox in the same SQL transaction as the case.
Consequences: + no lost events, + simple ops. - at-least-once delivery, so consumers must be idempotent. - small delivery delay.
Revisit when: event volume makes the outbox table a hotspot (measure lag and table size).
```

**Trap:** *"Nobody reads documents. Why would they read ADRs?"* → "Because they live in the repo, are one page, and are linked from the code and from PRs. I also cite them in design reviews, so they become part of how we talk."

**More:** [Roadmap: Monolith vs microservices, ADR](../../00_Roadmap/01_Remaining-Part.md) (to-do: write 3 ADRs for Case Management), [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md), [3_Nginx-LoadBalancer-Proxy.md](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md). Code: [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (the decision the example ADR records).

---

### Quick recall
Dependency rule: inward only, enforced by project references, `internal`, and architecture tests, and know your leaks (MediatR in Domain, MassTransit in Application). Same family: Hexagonal is ports and adapters, Onion is rings, Clean is rings with use cases. Repository: thin generic one is the anti-pattern, per-aggregate for writes plus a read service for queries. Rules: invariants in the aggregate, cross-aggregate in a domain service, orchestration in the handler. Anemic fine for CRUD, rich for complex domains, mine is a hybrid. 12 engineers: modular monolith, split on scaling, ownership, isolation or release triggers, avoid the distributed monolith. Strangler: facade, one seam, shadow, shift traffic, own the data, delete the old. Modules: contracts, schema and `DbContext` per module, permissions, tests, no cross-module joins. Over-layered CRUD: measure, drop ceremony, vertical slices, keep boundaries where rules live, record in an ADR. ADR: one page, context, options, decision, consequences, immutable, in the repo, via PR.

Next: Topic 27, Cross-Cutting Experience Questions.
