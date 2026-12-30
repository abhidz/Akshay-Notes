# 🚌 MassTransit — Basics & Messages

> **MassTransit** is a **distributed application framework for .NET** for building **message-based systems** that are **reliable under load, testable in development, and observable in production**.
> It is *more than a wrapper around a message broker* (RabbitMQ, Azure Service Bus, SQS…) — a complete application framework.

---

## 1️⃣ What is a message?

> The fundamental unit of work in a message-driven architecture: a **shape of data**, serialized (usually JSON), sent from one service to another.

- Messages must be **reference types**: `record`, `interface`, or `class`.
- **Four message types:** **commands, events, requests, responses**.

```csharp
public record OrderPlaced(Guid OrderId);          // event
public record CreateInvoice(Guid OrderId);        // command
```

### The four types

| Type | Meaning | Delivered to | Naming | Example |
|------|---------|--------------|--------|---------|
| **Command** | *Tells* a service to **do something** | **One** consumer | **Verb–Noun** | `SubmitOrder`, `UpdateCustomerAddress`, `UpgradeCustomerAccount` |
| **Event** | *Something has happened* | **Many** subscribers | **Noun–Verb (past tense)** | `OrderSubmitted`, `OrderPlaced` |
| **Request** | A question from a client to a service | One consumer | `Get…`/`Check…` | `GetCustomerAddress`, `GetJobStatus` |
| **Response** | Result of a request | The requesting client | Named after request | `GetCustomerAddressResponse`, `PaymentApproved` |

> A command like `SubmitOrder` → **only one consumer** implements `IConsumer<SubmitOrder>` (or one saga state machine has `Event<SubmitOrder>`).
> Events are **published** via `ConsumeContext` (inside a consumer), `IPublishEndpoint` (container scope), or `IBus` (standalone).
> Requests are initiated by a client and the response is consumed by the client.

---

## 2️⃣ Message envelope & headers

MassTransit wraps every sent/published message in an **envelope** carrying metadata:

| Header | Notes |
|--------|-------|
| **MessageId** | Auto — generated with `NewId.NextGuid` |
| **CorrelationId** | Set **by user** (or convention) — ties messages of one flow together |
| Source / Destination | Addresses |
| Message type | Used for routing |

- Headers read via `ConsumeContext`, set via `SendContext`.
- **Correlation:** assigned by the application, or **automatically by convention**, and should uniquely identify the operation/event.
- **Saga correlation** → [Saga](05-Saga.md).

---

## 3️⃣ Consumers

A **consumer** is a class that consumes one or more message types. For each, implement **`IConsumer<TMessage>`** and its `Consume` method.

```csharp
public interface IConsumer<in TMessage> : IConsumer where TMessage : class
{
    Task Consume(ConsumeContext<TMessage> context);
}

public class EmailConsumer : IConsumer<OrderPlaced>
{
    public async Task Consume(ConsumeContext<OrderPlaced> context)
        => Console.WriteLine($"Email for {context.Message.OrderId}");
}
```
- Consumers are connected to a **receive endpoint** (queue).
- MassTransit consumer types: **consumers, sagas, saga state machines, routing-slip activities, handlers**.

### Setup
```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddConsumers(typeof(Program).Assembly);            // scan consumers

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost");
        cfg.ConfigureEndpoints(context);                  // auto-create queues/exchanges per consumer
    });
});
```

---

## 🧠 Quick recall
- Message = record/class/interface. 4 types: **command, event, request, response**.
- Command = verb-noun, **one** consumer. Event = noun-past-tense, **many**.
- Envelope carries `MessageId` (auto) + `CorrelationId`.
- `IConsumer<T>.Consume(ConsumeContext<T>)`.
