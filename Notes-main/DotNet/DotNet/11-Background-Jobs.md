# ⏱️ Background Jobs

> **One line:** Tasks that run **outside the HTTP request/response lifecycle** — periodic tasks, long-running work, post-request processing.

---

## 1️⃣ `BackgroundService` (built on `IHostedService`)

```csharp
public class MyBackgroundService : BackgroundService
{
    private readonly ILogger<MyBackgroundService> _logger;
    public MyBackgroundService(ILogger<MyBackgroundService> logger) => _logger = logger;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            _logger.LogInformation("Background job running at: {time}", DateTimeOffset.Now);
            await Task.Delay(10000, stoppingToken);          // every 10 seconds
        }
    }
}

// Register
builder.Services.AddHostedService<MyBackgroundService>();
```

| Point | Detail |
|-------|--------|
| Create | Inherit `BackgroundService`, override `ExecuteAsync` |
| Runs | On a **background thread**, starts when the app starts |
| Periodic | Loop + `Task.Delay()` |
| Graceful stop | `CancellationToken` fires on app shutdown ([CancellationToken](14-CancellationToken.md)) |
| Register | `AddHostedService<T>()` |

> ⚠️ `BackgroundService` is a **singleton**. To use a Scoped service (like `DbContext`) inside → create a scope with `IServiceScopeFactory` ([DI](03-Dependency-Injection.md)).

## 2️⃣ `IHostedService` — startup/shutdown hooks

Run code when the app **starts** and **stops**:

```csharp
public class MyStartupService : IHostedService
{
    public Task StartAsync(CancellationToken ct) { Console.WriteLine("Application is starting..."); return Task.CompletedTask; }
    public Task StopAsync(CancellationToken ct)  { Console.WriteLine("Application is stopping..."); return Task.CompletedTask; }
}

builder.Services.AddHostedService<MyStartupService>();
```

## 3️⃣ When to use what

| Need | Use |
|------|-----|
| Simple loop / polling | `BackgroundService` |
| Run once at start / cleanup at stop | `IHostedService` |
| Scheduling, retries, persistence, dashboard | **Hangfire**, **Quartz.NET** |
| Reliable async messaging | Queue (RabbitMQ / Azure Service Bus) + consumer |

---

## 🧠 Quick recall
- `BackgroundService` → `ExecuteAsync(stoppingToken)`.
- Always honor `stoppingToken`.
- Singleton lifetime → scope your scoped deps.
