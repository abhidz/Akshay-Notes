# 🚌 NServiceBus Notes — Index

> Cleaned-up version of my OneNote `NServiceBus.one`.

| # | Topic | In one line |
|---|-------|-------------|
| 01 | [Basics, Endpoints, Messages, Routing](01-NServiceBus-Basics-Endpoints-and-Messages.md) | Endpoint, transport, command vs event, handlers |
| 02 | [Retries & Fault Tolerance](02-Retries-and-Fault-Tolerance.md) | Immediate / delayed / error queue, replay |
| 03 | [Sagas](03-Sagas.md) | Stateful handlers, `IAmStartedByMessages`, correlation |
| 04 | [Saga Order Flow & Compensation](04-Saga-Order-Flow-and-Compensation.md) | Happy path + rollbacks |

### 🔁 NServiceBus ↔ MassTransit
| Concept | NServiceBus | MassTransit |
|---------|-------------|-------------|
| Consumer | `IHandleMessages<T>` | `IConsumer<T>` |
| Command / Event | `Send` / `Publish` | `Send` / `Publish` |
| Saga | `Saga<TData>` | State machine (`MassTransitStateMachine`) |
| Retry | Immediate + Delayed, error queue | `UseMessageRetry`, `_error` queue |
| License | Commercial (open source) | Open-source core |

Related: [Microservices](../Microservices/README.md) · [MassTransit](../MassTransit/README.md) · [DDD](../DDD/README.md)
