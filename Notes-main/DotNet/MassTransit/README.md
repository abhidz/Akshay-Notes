# 🚌 MassTransit Notes — Index

> Cleaned-up version of my OneNote `MassTransit.one`. One topic per file, each ends with **🧠 Quick recall**.

| # | Topic | In one line |
|---|-------|-------------|
| 01 | [Basics & Messages](01-MassTransit-Basics-and-Messages.md) | 4 message types, envelope, `IConsumer<T>` |
| 02 | [Publish vs Send](02-Publish-vs-Send-and-RabbitMQ-Topology.md) | Event 1→many vs Command 1→1, RabbitMQ topology |
| 03 | [Request / Response](03-Request-Response.md) | Ask & wait with `IRequestClient<T>` |
| 04 | [Reliability](04-Reliability-Retry-DLQ-Outbox-Inbox.md) | Retry, DLQ, Dual-write, Outbox, Inbox, Idempotency |
| 05 | [Saga](05-Saga.md) | Orchestration, compensation, correlation |

### 🗺️ One-picture summary
```
Command  → Send()    → 1 queue  → 1 consumer          "Do this"
Event    → Publish() → exchange → N queues → N consumers   "It happened"
Request  → GetResponse() ⇄ RespondAsync()               "Ask & wait"

Reliability: Retry → Error queue │ Outbox (send) │ Inbox (receive) │ Idempotent consumer
Workflow:    Saga (orchestrator) + compensation
```

Related: [.NET notes](../DotNet/README.md) · [REST API notes](../RestApi/README.md)
