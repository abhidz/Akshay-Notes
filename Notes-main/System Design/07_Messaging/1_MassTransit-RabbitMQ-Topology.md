# MassTransit -> RabbitMQ: what gets created under the hood

Crux: **what MassTransit creates in RabbitMQ (connections, channels, exchanges, queues, bindings) for an Event (Publish, 2 consumers) and a Command (Send, 1 dedicated queue).**

Screenshots live in `Notes/MassTranist-RabbitMQ-Cmd&Event Mapping/`.

---

## 0. Prerequisites: the 5 ideas you need before reading

### 0.1 RabbitMQ building blocks

| Term | Plain meaning | Analogy |
|---|---|---|
| **Message** | The data being sent (JSON of `CaseCreatedEvent`). | A letter |
| **Producer / Publisher** | Code that sends a message. | Sender |
| **Consumer** | Code that receives and processes a message. | Reader |
| **Queue** | Storage where messages wait until a consumer takes them. Messages are **only ever consumed from queues**. | A mailbox |
| **Exchange** | A router. Producers send to an exchange, never directly to a queue. The exchange forwards to queues/exchanges that are bound to it. It stores nothing. | Post office sorting desk |
| **Binding** | A rule "forward from this exchange to that queue/exchange". | A forwarding rule |
| **Fanout exchange** | Copies every message to **all** things bound to it (ignores routing keys). MassTransit uses fanout everywhere. | Broadcast / group email |
| **Durable** | Survives a RabbitMQ restart. | Saved to disk |
| **Connection / Channel** | Connection = one TCP link from an app. Channel = a lightweight lane inside a connection (publishing and each consumer use a channel). | Phone line / call on that line |
| **Prefetch** | How many unacknowledged messages a consumer may hold at once (28 here). | Inbox limit |

Core rule: `Producer -> Exchange -> (binding) -> Queue -> Consumer`.

### 0.2 MassTransit terms

| Term | Meaning in this repo |
|---|---|
| **Bus** | The MassTransit instance inside a process. One bus = one RabbitMQ connection. |
| **Consumer** | A class implementing `IConsumer<T>` (e.g. `CaseCreateHandler`). Handles one message type. |
| **Receive endpoint** | `cfg.ReceiveEndpoint("EC.CaseInvestigation", ...)`. One queue + the consumers reading it. The name is the queue name. |
| **Publish** | Broadcast an **event** by message type. Anyone subscribed gets a copy. |
| **Send** | Deliver a **command** to one specific queue address. |
| **Contract** | The message class in `EC.Message` shared by producer and consumers. |

### 0.3 Type exchange vs endpoint exchange

MassTransit creates two kinds of exchanges. Both are normal RabbitMQ fanout exchanges; the difference is **what they represent**.

| | Type exchange | Endpoint exchange |
|---|---|---|
| Represents | A **message type** | A **receive endpoint** (a service's queue) |
| Name | `Namespace:ClassName`, e.g. `EC.Message:CaseCreatedEvent` | The endpoint name, e.g. `EC.CaseInvestigation` |
| Created for | Each message type that is published or consumed | Each `ReceiveEndpoint` |
| Used by | `Publish` (producer sends the event here) | `Send` (command goes to the endpoint) and as the target of type-exchange bindings |
| Forwards to | All endpoint exchanges that subscribed to that type | Its own queue |
| Count in our system | 2 (`CaseCreatedEvent`, `StartScreeningCommand`) | 3 (`EC.CaseInvestigation`, `EC.NotificationService`, `EC.ScreeningService`) |

Simple way to remember:

- **Type exchange = the announcement channel for one kind of message** ("a case was created"). Producers shout into it, and do not know who listens.
- **Endpoint exchange = the front door of one service's mailbox.** A service subscribes by binding its front door to the announcement channel.

```text
Publish(CaseCreatedEvent)
        |
        v
[ Type exchange  EC.Message:CaseCreatedEvent ]      <- "announcement channel" (one per message type)
        |  binding (exchange -> exchange) = the SUBSCRIPTION
        +----------------------------+
        v                            v
[ Endpoint exchange           [ Endpoint exchange
  EC.CaseInvestigation ]        EC.NotificationService ]   <- "front door" of each service
        |  binding                   |  binding
        v                            v
( Queue EC.CaseInvestigation )  ( Queue EC.NotificationService )   <- the mailbox
        |                            |
        v                            v
   consumer                      consumer
```

Why two exchange layers instead of binding the type exchange straight to the queue?

- A queue/endpoint can subscribe to **many message types** (one binding per type) without changing the queue.
- `Send` needs a stable address for the service (`queue:EC.ScreeningService`) that is independent of message types.
- Subscribing or unsubscribing is just adding or removing one binding. The producer is never touched.

An **exchange-to-exchange binding** is simply a binding whose target is another exchange instead of a queue (RabbitMQ supports this). That is how the type exchange forwards to each endpoint exchange.

### 0.4 Routing keys (and why we do not use them)

A **routing key** is a label on a message that a `direct` or `topic` exchange uses to decide which queues get it.

**Without a routing key (fanout, what MassTransit events use):** every bound queue receives every message. This is how MassTransit events usually work, and it is what this repo does.

**With a routing key (topic exchange):**

```text
Topic Exchange
      |
------------------------------
|            |               |
order.*   payment.*       audit.*      <- queue bindings (patterns)

Message: RoutingKey = order.created
Result:  only the queue bound to order.* receives it
```

**MassTransit reality (most projects):**

```csharp
await publishEndpoint.Publish<CaseCreatedEvent>(...);   // event: by type, fanout
await sendEndpoint.Send<StartScreeningCommand>(...);    // command: to one queue
```

No routing keys. MassTransit creates the exchanges and bindings for you.

| | Fanout (our setup) | Topic / direct with routing key |
|---|---|---|
| Who filters | The consumer (in code) | The broker (before the queue) |
| Setup | None | Exchange type + key on both sides |
| Use when | Default, simple, one message type per intent | One type must reach only some queues (by region, severity, tenant) |

---

## 1. TLDR

| | Event | Command |
|---|---|---|
| Meaning | "This happened" (`CaseCreatedEvent`) | "Do this" (`StartScreeningCommand`) |
| Sender API | `Publish` | `Send` |
| Receivers | 0..N (here 2) | exactly 1 (here 1) |
| Who decides destination | The **message type** (exchange named after the type) | The **sender** (queue address) |
| Mapping needed in code? | **No** | **Yes**, `EndpointConvention.Map<T>(uri)` (or explicit URI) |
| Without mapping | Works | `ArgumentException: A convention for the message type ... was not found` |

---

## 2. The flow in this repo

```text
EC.Api (MediatR CreateCaseCommand handler)
   |  Publish(CaseCreatedEvent)
   v
[Exchange: EC.Message:CaseCreatedEvent] (fanout)           <-- named after message TYPE
   |                                   |
   v                                   v
[Exchange: EC.CaseInvestigation]   [Exchange: EC.NotificationService]   (fanout, one per ReceiveEndpoint)
   |                                   |
   v                                   v
(Queue: EC.CaseInvestigation)      (Queue: EC.NotificationService)
   |                                   |
   v                                   v
CaseCreateHandler                   CaseCreateHandler
(CaseInvestigation.Console)         (NotificationService)
   |
   |  Send(StartScreeningCommand)  -- address: queue:EC.ScreeningService  (explicit, from EndpointConvention)
   v
(Queue: EC.ScreeningService)  <-- via exchange EC.ScreeningService
   |
   v
StartScreeningCommandHandler
(ScreeningService)
```

Process view:

```text
EC.Api --------------------> RabbitMQ <--------------------- EC.CaseInvestigation.Console
 (publisher)                                                  (consumer of event, sender of command)
                               ^   ^
                               |   +--------------------- EC.NotificationService (consumer of event)
                               +------------------------- EC.ScreeningService   (consumer of command)
```

---

## 3. Connections and channels

| Item | Rule |
|---|---|
| Connection | 1 TCP connection per **bus** (= per process calling `AddMassTransit` + `UsingRabbitMq`). 4 apps -> 4 connections, each tagged with the app name. |
| Channel | 1 publish/send channel per bus, plus 1 channel per **receive endpoint** (the consumer, prefetch default depends on CPU count, e.g. 28). |
| API (only publishes) | 1 channel (confirm mode, so it shows publish/confirm rates) |
| Consumer services | 2 channels each: consumer channel + send/publish channel (used for replies, `_error`/`_skipped` moves) |

Actual screen (4 connections: API has 1 channel, the 3 consumer services have 2 each):

![Connections](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Connection.png)

---

## 4. EVENT: Publish, 2 consumers

### 4.1 Contract (`EC.Message`)

```csharp
public class CaseCreatedEvent
{
    public int CaseId { get; set; }
    public Guid CorrelationId { get; set; }
}
```

### 4.2 Producer (`EC.Application`, MediatR handler)

```csharp
private readonly IPublishEndpoint _publishEndPoint;

await _publishEndPoint.Publish(new CaseCreatedEvent { CaseId = id, CorrelationId = correlationId });
```

No address, no mapping. The type decides the destination.

> Important: both services have a class named `CaseCreateHandler`, but they are **two different classes** in two different projects (own namespace, own code, own business logic). They only share the **event contract** `CaseCreatedEvent` from `EC.Message`.

### 4.3 Consumer 1: CaseInvestigation

Project `EC.CaseInvestigation.Console`, class `EC.CaseInvestigation.Console.Handlers.CaseCreateHandler`:

```csharp
public class CaseCreateHandler : IConsumer<CaseCreatedEvent>
{
    public async Task Consume(ConsumeContext<CaseCreatedEvent> context) { ... } // starts investigation, sends StartScreeningCommand
}

// registration (this project's ServiceRegistration.cs)
x.AddConsumers(typeof(CaseCreateHandler).Assembly);

cfg.ReceiveEndpoint("EC.CaseInvestigation", e =>
{
    e.ConfigureConsumer<CaseCreateHandler>(context);
});
```

### 4.4 Consumer 2: NotificationService

Project `EC.NotificationService`, class `EC.NotificationService.Handlers.CaseCreateHandler` (a different class, same name):

```csharp
public class CaseCreateHandler : IConsumer<CaseCreatedEvent>
{
    public async Task Consume(ConsumeContext<CaseCreatedEvent> context) { ... } // e.g. notify
}

// registration (this project's ServiceRegistration.cs)
x.AddConsumers(typeof(CaseCreateHandler).Assembly);

cfg.ReceiveEndpoint("EC.NotificationService", e =>
{
    e.ConfigureConsumer<CaseCreateHandler>(context);
});
```

The two registrations differ only in the **queue name** (and which handler class they bind, each from its own project). Same event, each service owns its own queue, so each gets its own copy (pub/sub).

### 4.5 What MassTransit creates in RabbitMQ

One shared object, created once (by whichever process starts first, publisher or consumer):

| Object | Name | Notes |
|---|---|---|
| Exchange (fanout, durable) | `EC.Message:CaseCreatedEvent` | The **type exchange**, named `Namespace:Class`. `Publish` always goes here. Not repeated per consumer. |

Then **the same 3 things per consumer service** (each is created when that service starts):

1. **Endpoint exchange**: the service's own entry exchange, named after its queue (from `ReceiveEndpoint`).
2. **Queue**: the service's own queue (from `ReceiveEndpoint`). It is also bound to the endpoint exchange (a small binding MassTransit adds automatically, not counted separately).
3. **Subscription binding**: type exchange `EC.Message:CaseCreatedEvent` -> the service's endpoint exchange (from `ConfigureConsumer`). This is what makes the service receive the event.

| Service / queue name | 1. Endpoint exchange | 2. Queue | 3. Subscription binding |
|---|---|---|---|
| `EC.CaseInvestigation` | Exchange `EC.CaseInvestigation` (from `ReceiveEndpoint`) | Queue `EC.CaseInvestigation` (from `ReceiveEndpoint`, bound to the endpoint exchange) | `EC.Message:CaseCreatedEvent` -> `EC.CaseInvestigation` (from `ConfigureConsumer`) |
| `EC.NotificationService` | Exchange `EC.NotificationService` | Queue `EC.NotificationService` | `EC.Message:CaseCreatedEvent` -> `EC.NotificationService` |

Total for the event: 1 type exchange + 2 endpoint exchanges + 2 queues + 2 exchange-to-exchange bindings (the 2 bindings are the subscriptions). A 3rd consumer service adds one more row, nothing else changes. See section 0.3 for what type and endpoint exchanges are.

Resulting chain (per consumer):

```text
EC.Message:CaseCreatedEvent  --bind-->  EC.<Service> (exchange)  --bind-->  EC.<Service> (queue)
```

All exchanges (3 endpoint exchanges + 2 type exchanges; the rest are RabbitMQ built-ins):

![Exchanges](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Exchange.png)

Type exchange `EC.Message:CaseCreatedEvent` -> bound to both consumer exchanges (this is the pub/sub fan-out):

![Event type exchange](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Exchange%20EC.MessageCaseCreatedEvent.png)

Endpoint exchange `EC.CaseInvestigation` (from type exchange, to its queue):

![Exchange CaseInvestigation](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Exchange%20EC.CaseInvestigation.png)

Endpoint exchange `EC.NotificationService`:

![Exchange NotificationService](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Exchange%20EC.NotificationService.png)

All queues:

![Queues](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Queues.png)

Queue `EC.CaseInvestigation` (1 consumer, prefetch 28, default exchange binding + endpoint exchange):

![Queue CaseInvestigation](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Queue%20EC.CaseInvestigation.png)

Queue `EC.NotificationService`:

![Queue NotificationService](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Queue%20EC.NotificationService.png)

### 4.6 Behaviours

- **Fan-out:** every bound queue gets a copy. If you add a 3rd consumer service with its own queue name, it receives the event with **zero change on the producer**.
- **Competing consumers:** 2 instances of the *same* service use the *same* queue name and share the load. Never give two different services the same queue name.
- **Routing keys are empty/ignored** (fanout).
- **Renaming or moving `CaseCreatedEvent` (namespace/class) creates a new exchange.** Old consumers silently stop receiving. Contracts are public API.
- **Publish before any queue exists** (no consumer ever started): message is dropped (no bound queue).

---

## 5. COMMAND: Send, 1 dedicated queue

### 5.1 Contract

```csharp
namespace EC.Message.Commands;

public class StartScreeningCommand
{
    public int CaseId { get; set; }
    public Guid CorrelationId { get; set; }
}
```

### 5.2 Receiver (ScreeningService)

```csharp
public class StartScreeningCommandHandler : IConsumer<StartScreeningCommand>
{
    public Task Consume(ConsumeContext<StartScreeningCommand> context) { ... }
}

// registration
x.AddConsumer<StartScreeningCommandHandler>();

cfg.ReceiveEndpoint("EC.ScreeningService", e =>
{
    e.ConfigureConsumer<StartScreeningCommandHandler>(context);
});
```

### 5.3 Sender (CaseInvestigation): the mapping is mandatory

```csharp
// ServiceRegistration, before AddMassTransit
EndpointConvention.Map<StartScreeningCommand>(new Uri("queue:EC.ScreeningService"));
```

```csharp
// inside the consumer: always await
await context.Send(new StartScreeningCommand { CaseId = id, CorrelationId = correlationId });
```

Alternative without the convention (explicit address at each call):

```csharp
var endpoint = await context.GetSendEndpoint(new Uri("queue:EC.ScreeningService"));
await endpoint.Send(new StartScreeningCommand { ... });
```

### 5.4 Why the mapping is needed (and not for events)

- **Event:** destination = message type -> exchange `EC.Message:CaseCreatedEvent`. Consumers subscribe themselves. Publisher knows nobody.
- **Command:** many queues could consume a type. MassTransit will not guess which one. The **sender must name the queue**.
- No mapping -> `ArgumentException: A convention for the message type EC.Message.Commands.StartScreeningCommand was not found`.
- The queue name in `queue:<name>` must match the `ReceiveEndpoint` name **exactly (case-sensitive)**. A typo does not throw: MassTransit creates an orphan queue and the message sits there.

### 5.5 What gets created

| Object | Name | Notes |
|---|---|---|
| Queue (durable) | `EC.ScreeningService` | The command's dedicated queue |
| Exchange (fanout) | `EC.ScreeningService` | Endpoint entry exchange, bound to the queue |
| Exchange (fanout) | `EC.Message.Commands:StartScreeningCommand` | Created by the consumer topology (consumer binds for the type it consumes). **The sender does not use it.** |

Send path (direct, ignores the type exchange):

```text
CaseInvestigation --Send--> queue:EC.ScreeningService --> StartScreeningCommandHandler
```

Because the type exchange exists, a `Publish(StartScreeningCommand)` would also reach the screening queue, and any future consumer of that type too. **Do not publish commands.** Use `Send`. (To stop the type exchange being created for a command-only endpoint: `e.ConfigureConsumeTopology = false;` inside the `ReceiveEndpoint`.)

Type exchange `EC.Message.Commands:StartScreeningCommand` -> `EC.ScreeningService` (exists, but `Send` bypasses it):

![Command type exchange](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Exchange%20EC.Message.Commands%20StartScreeningCommand.png)

Endpoint exchange `EC.ScreeningService`:

![Exchange ScreeningService](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Exchange%20EC.ScreeningService.png)

Queue `EC.ScreeningService`:

![Queue ScreeningService](MassTranist-RabbitMQ-Cmd&Event%20Mapping/Queue%20EC.ScreeningService.png)

### 5.5.1 Behaviours

- Receiver down: messages wait in `EC.ScreeningService` (Ready count up) and drain when it starts. Good demo for the notes.
- 2 instances of ScreeningService = same queue = load shared.
- Business refusal: reply with an event (`ScreeningFailed`), do not throw (throw = retry, then `_error`).

---

## 6. Pitfalls we already hit

| Symptom | Cause | Fix |
|---|---|---|
| Command handler never runs, no error | `Send` not awaited inside `Consume` (exception swallowed in the `Task`) | `await` every `Send`/`Publish` |
| `A convention for the message type ... was not found` | No `EndpointConvention.Map` for the command | Map once at startup (5.3) |
| Message stays in a queue nobody consumes | Mapped queue name differs from `ReceiveEndpoint` name | Same constant on both sides (e.g. `QueueNames.Screening` in `EC.Message`) |
| Consumer not receiving event | Consumer not added/registered, or contract moved/renamed | Check `AddConsumers`, `ConfigureConsumer`, exchange name in UI |

---

## 7. Where the outbox changes this (Phase 1 of the roadmap)

Topology stays identical. Only the first hop changes: the API writes the event to the DB outbox table in the same transaction as the aggregate, and the delivery service performs the same `Publish` to `EC.Message:CaseCreatedEvent`.

See [ProductionPatternsRoadmap.md](ProductionPatternsRoadmap.md).

---

## 8. Reading the screenshots

- Connections: 4 apps, 4 connections. Channels: `EC.Api` 1, each consumer service 2.
- Exchanges: 5 custom, all `fanout` + durable: 2 type exchanges (`EC.Message:CaseCreatedEvent`, `EC.Message.Commands:StartScreeningCommand`) and 3 endpoint exchanges.
- Queues: exactly 3, one per service. No `_error` / `_skipped` queue yet (created on the first failure).
- Each queue: 1 consumer, prefetch 28, bindings = default exchange + its endpoint exchange.
