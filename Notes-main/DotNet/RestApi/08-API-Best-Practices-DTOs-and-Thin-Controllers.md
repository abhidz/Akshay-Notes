# 🏆 Web API Best Practices — DTOs, Thin Controllers, Design

## 1️⃣ Data Transfer Objects (DTO)

> An object **all about transferring data** — plain POCO with **no behaviour, only state** (properties). Doesn't inherit from types defined in external dependencies. All properties public.

| Practice | Detail |
|----------|--------|
| Separate **request/command** DTOs vs **response/result** DTOs | Don't reuse |
| Use **many tiny models** | Not one giant model |
| **Property addition is OK, removal is breaking** | Plan for versioning |
| Add **validation annotations** to DTOs | Not to domain entities |
| Don't expose **domain entities** / DB structure | Avoid **database concept leakage** |

---

## 2️⃣ Robust API design — Postel's Law (Robustness Principle)

> **Be conservative (give less) in what you send; be liberal (accept more) in what you accept** — analogy for response & request.

### ❌ Common API mistakes
- Leaking **database concepts / internal details**
- Returning **too much** data **or too little** (→ many extra calls)
- **Breaking changes without versioning** ([API Versioning](../DotNet/10-API-Versioning.md))
- **No client control** over response size → provide **filtering & paging** tools
- No/poor **documentation**
- **No standard names**; inconsistent shapes

---

## 3️⃣ 🪶 Keep controllers thin

**A typical controller action does:**
1. Validate the incoming API model *(done by `[ApiController]` ✔️)*
2. Map the incoming model → business model
3. Use an abstraction to persist the model (and other work)
4. Map business model → API model
5. Return an appropriate HTTP result

**Move to the service layer:** mapping, persistence, other work. The controller should only **call service → pass request → get back result DTO → return HTTP result**.

```csharp
[HttpPost("/payments")]
public IActionResult Post([FromBody] PaymentRequest? request)
{
    var result = _paymentService.Add(request);                  // all logic in service
    return result.AsActionResult();                             // e.g. Ardalis.Result
}
```

| Problem with **large controllers** | Fix |
|-----------------------------------|-----|
| **Lack of cohesion**, more dependencies & coupling | Minimize controller size |
| Business logic / data-access in controller | **Avoid business logic & data access** in controllers |
| Repetitive code | Move to **filters** |
| Consistent policies | **Filter / Middleware** = consistent policy; if no MVC details needed → **middleware** |

### 🔗 Mediator (MediatR) pattern — loose coupling
```
Controller → _mediator.Send(new SomeRequest())
                 ↓  finds handler for typeof(SomeRequest)
         IRequestHandler<TRequest,TResponse>  → returns TResponse
```
- `IRequest<TResponse>` defines the request; handler implements `IRequestHandler<TRequest,TResponse>`.
- **Scan for types** that implement the interface; **no compile-time dependencies** between caller and handler.
- Reduces coupling by keeping objects from referring to each other; lets you vary interactions independently.

---

## 4️⃣ Minimal API organization (separation of concerns)
Two ways (put in a `MinimalApi` folder):
1. Consider **`MinimalApi.Endpoint`** (one class per endpoint) library.
2. Use **extension methods on `app`** (`app.MapPaymentEndpoints()`).

```csharp
app.MapPost("/payments", (PaymentRequest req) => { /* add payment */ return Results.Ok(); });
```

---

## 5️⃣ MVC gives you…
Attribute routing · content negotiation · model validation (`[ApiController]` auto 400) · filters · formatters — "MVC provides the best features".

---

## 🧠 Quick recall
- **DTOs:** many tiny, no behaviour, property add ✔️ / removal ❌.
- **Postel:** send less, accept more.
- **Thin controllers:** controller → service/mediator → result.
- Repetitive logic → **filters/middleware**.
