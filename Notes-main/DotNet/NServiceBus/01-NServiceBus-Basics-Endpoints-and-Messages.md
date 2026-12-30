# 🚌 NServiceBus — Basics, Endpoints, Messages & Routing

> **NServiceBus** (by **Udi Dahan**; open source but **not free**) = a **.NET messaging framework** that sits on top of messaging infrastructure (RabbitMQ, Azure Service Bus, SQL Server, Kafka…) and enables **sending/receiving messages in a loosely coupled way**.

It handles **low-level serialization, threading, transaction management, retries**, concurrency, scaling out-of-the-box — "just grab the NuGet package". *Building a distributed system correctly from scratch is very difficult.*

**Benefit:** **less platform, behaviour and temporal coupling**.

---

## 1️⃣ Why messaging? (the problem)

Web server waiting until the request is processed before returning to the user → **too much load on server, orders get lost**.
```
end user → order process service → web service → DB      (user waits; if something fails, order lost)
```
**With messaging:** web layer **sends a command and returns**; processing happens async in a separate endpoint — *"divide each process into discrete message handlers executed when a message arrives"*.

---

## 2️⃣ Endpoint 🔌

> A **logical component capable of sending and receiving messages**, identified by a **name**, containing a collection of **message handlers and sagas**.

| Term | Meaning |
|------|---------|
| **Endpoint** | Logical entity (name + code), communicates with other endpoints via messaging; **an owner responsible for processing messages** |
| **Endpoint instance** | **Physical** deployed instance on one server; each has an **input queue** |
| **Scale-out** | Add more endpoint instances; the collection still represents **one logical endpoint** |

```csharp
var endpointConfiguration = new EndpointConfiguration("Billing");   // creates a queue named "Billing"

var transport = endpointConfiguration.UseTransport<RabbitMQTransport>();   // pick transport
```
- **EVERY service has an endpoint.**
- Endpoint config = *all settings that determine how the endpoint operates*.
- NServiceBus **scans all assemblies in the bin dir** to find handlers/messages (can restrict by assembly / namespace / class).
- Depending on configuration it **creates queues / schemas** automatically.

---

## 3️⃣ Transports 🚚

> NServiceBus contains an **abstraction for underlying queuing technologies**. An implementation for a given queuing technology = a **"transport"**.

- Transports are **easily configurable** (RabbitMQ / SQL Server / Azure Service Bus…) → *"abstract + easy to switch + architectural decision"*; **no other code changes needed to swap**.
- Lets teams spend more time on **business features**, less on queuing-tech details.
- Examples: **MSMQ** (native to Windows, lack in .NET Core), **SQL Server** (**table as queue**, "use for transaction"), **RabbitMQ** (exchange routes to queue; all OSes), **Azure Storage Queues**, **Azure Service Bus**, Amazon SQS.
- Docs: *docs.particular.net/transports*.

---

## 4️⃣ Messages

> A **message** = a collection of data sent via **one-way communication** between two endpoints. Just **simple classes** (POCOs); serialized/deserialized by a **serializer** (default XML; Newtonsoft JSON; BSON deprecated v7+) — **same serializer on sender and receiver**.

### Command vs Event ⭐

| | **Command** (`ICommand`) | **Event** (`IEvent`) |
|---|--------------------------|----------------------|
| Meaning | **"Please do something"** | **"Something has happened"** |
| Naming | Imperative: `ChargeCreditCard`, `PlaceOrder` | **Past tense**: `OrderPlaced`, `CreditCardCharged` |
| Senders | **One or more** | **Exactly 1** (single logical owner) |
| Receivers | **Exactly 1** | **Zero or more** |
| Sent via | `Send()` | `Publish()` |
| Subscribe? | ❌ Cannot be subscribed to | ✅ Can be subscribed/unsubscribed |
| Coupling | Tighter | Loose |
| Routing | `routing.RouteToEndpoint(...)` | `routing.RegisterPublisher(...)` |
| Owner | Sent **to** the logical owner | Published **by** the logical owner |

> **Request/Response:** reply messages are **neither a command nor an event** — `context.Reply(response)`.
> Message does not have a **return value** like a web service.

### Handlers
```csharp
public class DoSomethingHandler : IHandleMessages<DoSomething>
{
    public Task Handle(DoSomething message, IMessageHandlerContext context)
    {
        // handle…
        return Task.CompletedTask;
    }
}
```
- `Handle()` is invoked when a message of type `T` arrives; **one class can implement multiple `IHandleMessages<T>`**.
- ⚠️ **A new handler instance is created for every message** — you **can't keep state in a private field between messages**. *(→ that's why Sagas exist.)*
- Handler code is wrapped in **try/catch + a transaction** (if transport supports it).

### Sending
```csharp
await context.Send(new DoSomething());                       // routed by config
await context.Send("Destination", command);                  // explicit (not recommended mostly)
await context.SendLocal(command);                            // to itself
await context.Publish(new OrderPlaced { OrderId = id });     // event
await endpointInstance.Send(...);                            // from startup code
```

### Routing configuration
```csharp
var routing = transport.Routing();
routing.RouteToEndpoint(typeof(CreateOrder), "Amazon.Billing");              // command → ONE owner
routing.RouteToEndpoint(typeof(DoSomething).Assembly, "SomeEndpoint");       // whole assembly
routing.RouteToEndpoint(typeof(DoSomething).Assembly, "Specific.Namespace", "SomeEndpoint");  // assembly + namespace
// Events — publisher routing; if 2 routes specified for one type, the LATEST is picked
```
- **For a command there must be only ONE receiver.**
- Message should be **shared** (a shared contracts assembly) between endpoints.
- `SendLocal` → destination already known.

---

## 🧠 Quick recall
- **Endpoint** = logical owner; **instance** = physical copy.
- **Transport** = pluggable queue tech.
- **Command** = Send → 1 receiver. **Event** = Publish → 0..n receivers.
- Handlers are **stateless**, new instance per message.
- Compare: [MassTransit basics](../MassTransit/01-MassTransit-Basics-and-Messages.md).
