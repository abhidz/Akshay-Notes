# 🧱 Everything in `Program.cs` (from .NET 6)

> **One line:** Since .NET 6 there's **no `Startup.cs`** — services and middleware are configured in a single `Program.cs` using **minimal hosting**.

| Era | Where config lives |
|-----|-------------------|
| **≤ .NET 5** | `Startup.cs` → `ConfigureServices()` + `Configure()` |
| **.NET 6+** | `Program.cs` only (top-level statements) |

---

## 1️⃣ The 4-step flow

```csharp
var builder = WebApplication.CreateBuilder(args);   // 1. Create the builder

builder.Services.AddControllers();                  // 2. Register services (DI)
builder.Services.AddSwaggerGen();

var app = builder.Build();                          // 3. Build the app

app.UseHttpsRedirection();                          // 4. Configure middleware
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();                                          // 5. Start (listen for requests)
```

| Step | What happens |
|------|--------------|
| `CreateBuilder(args)` | Creates `WebApplicationBuilder`; loads config (`appsettings.json`, env vars, args); sets up logging |
| `builder.Services.AddXyz()` | Register services in the **DI container** |
| `builder.Build()` | Converts builder → `WebApplication`. **DI container is finalized** — no more service changes |
| `app.UseXyz()` | Build the request pipeline (middleware) |
| `app.Run()` | Starts Kestrel, listens for HTTP requests |

> 🔒 Services must be registered **before** `Build()`. After it, the container is locked.

---

## 2️⃣ What typically goes where

### 🔹 Services (`builder.Services`)
- `AddControllers()`
- `AddDbContext<T>()` — EF Core
- `AddAuthentication()` / `AddAuthorization()`
- `AddSwaggerGen()` — API docs
- `AddCors()`
- `AddHttpClient()`
- `Configure<T>()` — Options pattern
- MediatR, FluentValidation, AutoMapper
- `AddHostedService<T>()` — background services
- Your own: `AddScoped / AddSingleton / AddTransient`

### 🔹 Middleware (`app.UseXyz`)
```csharp
if (app.Environment.IsDevelopment())      // Swagger in Development only
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();   // Force HTTPS
app.UseStaticFiles();
app.UseCors("AllowSpecificOrigin");
app.UseAuthentication();     // before…
app.UseAuthorization();      // …authorization
app.UseExceptionHandler();
app.MapControllers();        // Map endpoints
```

---

## 3️⃣ Old vs New

```csharp
// ≤ .NET 5 (Startup.cs)
public void ConfigureServices(IServiceCollection services) { services.AddMvc(); }
public void Configure(IApplicationBuilder app, IWebHostEnvironment env) { app.UseRouting(); ... }
```
```csharp
// .NET 6+ (Program.cs) — same thing, one file
builder.Services.AddControllers();
app.MapControllers();
```

> 💡 `UseRouting()` / `UseEndpoints()` are added **implicitly** by `WebApplication` — you just call `MapControllers()`.

---

## 🧠 Quick recall
- `Startup.cs` → gone from .NET 6. 
- Order: **config → services → Build → middleware → Run**.
- Swagger only in Development.
- Related: [Hosting](05-Hosting.md), [Middleware](02-Middleware.md), [DI](03-Dependency-Injection.md).
