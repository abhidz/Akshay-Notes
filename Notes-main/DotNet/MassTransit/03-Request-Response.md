# 🙋 Request / Response (Ask & Wait)

> **Request/Response = ask a question and wait for the answer** — the messaging equivalent of an API check.

**Scenario:** *Order Service needs to ask Payment Service — "is payment done or not?"*

| 🌐 HTTP API way | 📨 Messaging way |
|-----------------|------------------|
| `GET /payments/{orderId}` | `IRequestClient<CheckPayment>.GetResponse<PaymentApproved>(...)` |

---

## 1️⃣ Consumer (Payment Service) — responds

```csharp
public record CheckPayment(Guid OrderId);
public record PaymentApproved(bool Approved);

public class CheckPaymentConsumer : IConsumer<CheckPayment>
{
    public async Task Consume(ConsumeContext<CheckPayment> context)
    {
        bool approved = true;
        await context.RespondAsync(new PaymentApproved(approved));   // reply to the requester
    }
}
```

## 2️⃣ Client (Order Service) — asks & waits

```csharp
public class OrderService
{
    private readonly IRequestClient<CheckPayment> _client;
    public OrderService(IRequestClient<CheckPayment> client) => _client = client;

    public async Task CheckPayment()
    {
        var response = await _client.GetResponse<PaymentApproved>(new CheckPayment(Guid.NewGuid()));
        Console.WriteLine(response.Message.Approved);
    }
}
```

## 3️⃣ Register
```csharp
x.AddConsumer<CheckPaymentConsumer>();
x.AddRequestClient<CheckPayment>();
```

---

## 📊 Publish vs Send vs Request/Response

| Pattern | Analogy | Waits for answer? |
|---------|---------|:-----------------:|
| **Publish** | "📣 Announcing" — Fire & Forget | ❌ |
| **Send** | "📝 Do this" | ❌ |
| **Request/Response** | "❓ Ask and wait" | ✅ |

- Responses are named after the request (`GetCustomerAddress` → `GetCustomerAddressResponse`).
- Has a **timeout** (default 30 s) → `RequestTimeoutException` if no reply.
- ⚠️ Introduces **temporal coupling** (caller waits) — use sparingly; prefer events for async flows.

---

## 🧠 Quick recall
- `IRequestClient<TRequest>.GetResponse<TResponse>()` + consumer calls `context.RespondAsync()`.
- It's an *HTTP-like* sync interaction over messaging.
