# 📮 Publish vs Send & RabbitMQ Topology

## 🧠 Mental model

| | **RabbitMQ thinking** | **MassTransit thinking** |
|---|----------------------|--------------------------|
| Concepts | routing-key, exchange, bindings (**you create them manually**) | **message type** |
| How | You wire everything by hand | **Configure once** — MassTransit **creates all RabbitMQ objects automatically** |

> **MassTransit uses the message type to create the routing topology.**

---

## 1️⃣ Event = **Publish** 📣 (1 message → many handlers)

```csharp
await publishEndpoint.Publish(new OrderPlaced(orderId));      // "Fire and forget"
```

```csharp
public class EmailConsumer     : IConsumer<OrderPlaced> { ... Console.WriteLine($"Email for {context.Message.OrderId}"); }
public class InventoryConsumer : IConsumer<OrderPlaced> { ... Console.WriteLine("Reserve inventory"); }
```

**What MassTransit creates when the app starts:**
```
Exchange: OrderPlaced        ← named after the message type
   ├── binding ──▶ Queue: email-consumer      ──▶ EmailConsumer
   └── binding ──▶ Queue: inventory-consumer  ──▶ InventoryConsumer
```
- ≈ **RabbitMQ Fanout / Pub-Sub**.
- **Routing key?** Not needed — the **exchange is the message type** (MassTransit handles bindings).
- Each consumer gets **its own queue** → **every** subscriber receives a copy.
- **Rule: 1 message → many handlers.**

---

## 2️⃣ Command = **Send** 🎯 (1 message → 1 handler)

```csharp
var sendEndpoint = await bus.GetSendEndpoint(new Uri("queue:create-invoice"));
await sendEndpoint.Send(new CreateInvoice(orderId));          // "Do this"
```
```csharp
public class CreateInvoiceConsumer : IConsumer<CreateInvoice> { ... }
```
- A queue (`create-invoice`) is created for the command's consumer.
- ≈ **RabbitMQ Direct routing / command**.
- MassTransit knows **exactly which queue** should handle this command.
- **Rule: 1 message → 1 logical handler.**

### ❓ What if one command has multiple handlers?
- **Don't.** A command should have **only one consumer type** (one logical handler).
- If you need many handlers → it's really an **event** → use **Publish**.

---

## 3️⃣ Scaling — Competing Consumers

- **One queue can have multiple consumer instances** (scale out).
- RabbitMQ **distributes messages among consumers** automatically → **for each message only ONE consumer processes it**.
- Called the **Competing Consumers** pattern.

```
            ┌──▶ Instance A
 Queue ─────┼──▶ Instance B     (each message goes to exactly ONE instance)
            └──▶ Instance C
```

---

## 4️⃣ Publish vs Send — side by side

| | **Publish (Event)** | **Send (Command)** |
|---|---------------------|--------------------|
| Meaning | "**Something happened**" | "**Do this**" |
| Receivers | **Many** (each with own queue) | **One** |
| Sender knows receivers? | ❌ No (decoupled) | ✅ Knows the destination queue |
| RabbitMQ pattern | Fanout / Pub-Sub | Direct |
| Naming | Past tense: `OrderPlaced` | Verb: `CreateInvoice` |
| Method | `Publish()` | `Send()` |
| Exchange | **Message-type exchange** | Queue (default) |

### 🏗️ Easy architect rule
- **Event (Publish)** → many consumers, loose coupling.
- **Command (Send)** → one owner, directed.

---

## 🧠 Quick recall
- **Publish = Fire & forget, 1→many.** **Send = Do this, 1→1.**
- Exchange named after **message type**; queue per consumer.
- Many consumer **instances** on one queue = scale-out (competing consumers).
