# 🎯 DDD Notes — Index

> Merged & cleaned from two OneNote notebooks: **`DDD.one`** and **`Domain Driven Design.one`**.

| # | Topic | In one line |
|---|-------|-------------|
| 01 | [Why & Basics](01-DDD-Why-and-Basics.md) | Business complexity, ubiquitous language, when (not) to use |
| 02 | [Strategic DDD](02-Strategic-DDD.md) | Subdomains, Bounded Context, DDD vs Microservices, Context Map patterns (ACL!) |
| 03 | [Tactical DDD](03-Tactical-DDD.md) | Entity, Value Object, Aggregate, Domain Service, constructors, factory, AutoMapper |
| 04 | [Architecture](04-Architecture-Clean-Onion-CQRS.md) | Onion/Clean layers, dependency rules, CQRS |
| 05 | [Messaging & RabbitMQ](05-Messaging-and-RabbitMQ-for-DDD.md) | Exchange/queue/binding, ack, retry, DLQ |

### 🗺️ One-picture
```
STRATEGIC  : Subdomain (business area) → Bounded Context (meaning boundary) → Context Map (relationships)
TACTICAL   : Entity · Value Object · Aggregate(root) · Domain Service · Factory · Repository · Domain Event
ARCHITECTURE: Presentation → Application → Domain ← Infrastructure
```

Related: [Microservices](../Microservices/README.md) · [Clean Code](../CleanCode/README.md) · [Design Patterns](../DesignPattern/README.md)
