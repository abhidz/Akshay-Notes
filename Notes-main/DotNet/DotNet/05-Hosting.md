# 🏠 Hosting in .NET Core

> **Hosting** = running your app on a server so users can reach it over a network. The **Host** is the foundation: it manages **lifecycle, configuration, DI, logging**.

---

## 1️⃣ Key players

```
Client ──HTTP──▶ [ Reverse Proxy: IIS / Nginx ]  (optional)
                          │
                    [ Kestrel ]  ← web server
                          │
                    [ Host ]  ← lifecycle + DI + config + logging
                          │
                     Your App (middleware → endpoints)
```

| Player | Role |
|--------|------|
| **Kestrel** | Default, cross-platform, high-performance web server built into .NET. Parses HTTP, serves responses, handles TLS. |
| **IIS** | Windows-only server: load balancing, caching, request queueing, process management. Heavier/slower than Kestrel. |
| **Nginx / Apache** | Used as **reverse proxy** in front of Kestrel on Linux. |
| **Host** | Starts/stops the app, owns DI, config, logging. |

### Kestrel
- ✅ Lightweight, fast, cross-platform
- ✅ Standalone or behind a reverse proxy
- ✅ Docker / Kubernetes friendly, cloud-native
- ✅ TLS out of the box
- Best for: APIs, microservices, small/containerized apps.

### IIS
- ✅ Great for **legacy ASP.NET** apps, large monoliths, Windows Server shops
- ❌ Windows-only, heavier

> 🧠 **In short:** all modern apps use **Kestrel alone** — it supports Docker and Kubernetes.

```csharp
builder.WebHost.UseKestrel();            // explicit Kestrel
builder.WebHost.UseIISIntegration();     // enable IIS support
```

---

## 2️⃣ Types of Hosts (evolution)

| Host | Version | For | Status |
|------|---------|-----|--------|
| **Web Host** (`IWebHost`) | .NET Core 1.x–2.x | Web-only apps | ❌ Deprecated (use Generic Host from 3.0) |
| **Generic Host** (`IHost`) | .NET Core 2.1 / 3.x+ | **Any** app — web, worker, console | ✅ |
| **WebApplication** | **.NET 6+** | Simplified host for web (wraps Generic Host) | ✅ **Best / newest** |

### Web Host (old)
- Created with `WebHost.CreateDefaultBuilder()`, HTTP-only, used `Startup.cs`.

### Generic Host (`IHost`)
- General-purpose: console apps, **worker services**, background tasks, also web.
- Configures DI, logging, configuration.

```csharp
var host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((ctx, services) =>
    {
        services.AddHostedService<Worker>();
    })
    .Build();

host.Run();   // blocks until app stops
```

`CreateDefaultBuilder` sets up: Kestrel, logging, configuration (`appsettings`, env vars, secrets), DI.

| Builder method | Does |
|----------------|------|
| `ConfigureAppConfiguration` | Load app settings, env vars, secrets |
| `ConfigureServices` | Register services in DI |
| `ConfigureLogging` | Set up logging providers |
| `Build()` | Creates the `IHost`. After this, **host config is locked** |
| `Run()` | Starts host synchronously; blocks until stopped |

### `WebApplication` (.NET 6+) ⭐
Combines **Host + WebHost + Startup** in one fluent API:
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapGet("/", () => "Hello, World!");
app.Run();   // Kestrel is running!
```

---

## 3️⃣ Worker Service (non-web host)

```csharp
public class Worker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            Console.WriteLine("Worker running at: {0}", DateTimeOffset.Now);
            await Task.Delay(1000, stoppingToken);
        }
    }
}
```
→ See [Background Jobs](11-Background-Jobs.md).

---

## 🧠 Quick recall

| | Web Host | Generic Host | WebApplication |
|---|---|---|---|
| Web apps | ✅ | ✅ | ✅ |
| Non-web (worker/console) | ❌ | ✅ | ❌ (web-focused) |
| Era | ≤ 2.x | 3.x+ | **6.0+** |
| Use | legacy | background + web | **default for new web apps** |
