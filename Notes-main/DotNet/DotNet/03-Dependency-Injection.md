# 💉 Dependency Injection (DI) in .NET

> **One line:** A class receives its dependencies **from outside** instead of creating them with `new`. .NET Core has a **built-in container** (`IServiceCollection`).

```csharp
// ❌ Tight coupling
var service = new EmailService();

// ✅ DI — container gives it to you
public class OrderService(IEmailService email) { ... }
```

---

## 1️⃣ The 3 lifetimes

| Lifetime | Instance created | Use for | Example |
|----------|------------------|---------|---------|
| **Transient** | Every time requested | Lightweight, stateless | Validators, formatters |
| **Scoped** | Once **per HTTP request** | Per-request state, DB | `DbContext`, repositories |
| **Singleton** | Once for **app lifetime** | Shared / stateful, expensive | Cache, config, `HttpClient` factory |

```csharp
services.AddTransient<IMyService, MyService>();
services.AddScoped<IRepository, Repository>();
services.AddSingleton<ILogger, Logger>();

// Open generic
services.AddTransient(typeof(IRepository<>), typeof(Repository<>));
```

### Why `DbContext` = Scoped?
All operations in one request must share the **same DB instance** → transaction consistency + good performance.

```csharp
// All 3 actions below use the SAME DbContext instance within one request
foreach (var action in employeeActions) { /* add / update / delete */ }
```

---

## 2️⃣ Ways to register (with code)

### a) Basic
```csharp
builder.Services.AddScoped<IEmployee, Employee>();
```

### b) Factory (dynamic creation)
When creation depends on config or runtime conditions:
```csharp
services.AddScoped<IMyService>(provider =>
{
    var config = provider.GetRequiredService<IConfiguration>();
    return new MyService(config["ApiUrl"]);
});
```

### c) Feature-flag based
```csharp
services.AddScoped<IMyService>(provider =>
{
    var flags = provider.GetRequiredService<IFeatureFlags>();
    return flags.IsFeatureEnabled("NewFeature") ? new MyNewService() : new MyOldService();
});
```

### d) Conditional by environment
```csharp
if (env.IsDevelopment()) services.AddScoped<IMail, FakeMail>();
else                     services.AddScoped<IMail, SmtpMail>();
```

### e) ⭐ Conditional by **request path** (IMP)
```csharp
builder.Services.AddTransient<DemoA>();   // ← concrete classes MUST be registered
builder.Services.AddTransient<DemoB>();

builder.Services.AddTransient<IDemo>(provider =>
{
    var http = provider.GetRequiredService<IHttpContextAccessor>().HttpContext;
    return http.Request.Path.StartsWithSegments("/OverviewApi")
        ? provider.GetRequiredService<DemoA>()
        : provider.GetRequiredService<DemoB>();
});
```
Options for per-branch behaviour:
1. **Factory + `IHttpContextAccessor`** → easy ✅
2. **Branch-specific `ServiceProvider`** → advanced, not recommended ⚠️ (see [Middleware](02-Middleware.md))

---

## 3️⃣ Ways to **inject**

```csharp
// Constructor (preferred)
public OrdersController(IOrderService svc) { }

// Action parameter
public IActionResult Get([FromServices] IProductService svc) => Ok();

// ❌ Service Locator (avoid — hides dependencies, tight coupling)
var s = serviceProvider.GetService<IMyService>();
```

---

## 4️⃣ 🧨 Scoped service inside a Singleton (Captive Dependency)

```csharp
public class ServiceA : IServiceA          // Singleton
{
    private readonly IServiceB _b;         // Scoped  ❌ BAD
    public ServiceA(IServiceB b) => _b = b;
}
```

**Problem:** `ServiceA` lives forever, `ServiceB` lives one request → `_b` is **disposed** after the first request, then `ServiceA` uses a dead object.

### ❓ "ServiceA still references ServiceB — why is it disposed? Doesn't the GC keep it alive?"
> **Scoped services are owned by the DI container, not the GC.**
> At the end of the request the container **explicitly calls `Dispose()`** on every scoped service it created. A live reference doesn't stop that — disposal ≠ garbage collection.

In *Development*, .NET even throws at startup (**scope validation**) to warn you.
(For Transient this never occurs — they're never reused.)

### ✅ Fix — `IServiceScopeFactory`
```csharp
public class ServiceA : IServiceA
{
    private readonly IServiceScopeFactory _scopeFactory;
    public ServiceA(IServiceScopeFactory f) => _scopeFactory = f;

    public void DoSomething()
    {
        using var scope = _scopeFactory.CreateScope();
        var b = scope.ServiceProvider.GetRequiredService<IServiceB>();
        b.PerformScopedOperation();
    }   // scope disposed here, cleanly
}
```

---

## 5️⃣ Pitfalls & best practices ✅

- ⚠️ **Singleton holds state across requests** → thread-safety issues in high traffic.
- Stateless services → **don't** make them singleton "just because".
- Never inject Scoped into Singleton (use `IServiceScopeFactory`).
- Avoid Service Locator.
- Register concrete types when using factories.
- Services registered globally are available to **all** controllers.

---

## 🧠 Quick recall

| Lifetime | Lives for | Per request same? |
|----------|-----------|:-----------------:|
| Transient | each injection | ❌ new each time |
| Scoped | one request | ✅ same within request |
| Singleton | entire app | ✅ same always |
