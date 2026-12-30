# ⚡ Minimal APIs

> **One line:** A lightweight alternative to controllers for building HTTP APIs — **introduced in ASP.NET Core 6**.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// GET — simple
app.MapGet("/", () => "Hello, Minimal API!");

// GET — with DI-injected service
app.MapGet("/message", (IMyService myService) => myService.GetMessage());

// POST — read body
app.MapPost("/api/messages", async (HttpContext context) =>
{
    var body = await new StreamReader(context.Request.Body).ReadToEndAsync();
    context.Response.ContentType = "text/plain";
    await context.Response.WriteAsync($"Received message: {body}");
});

app.Run();
```

## ✅ Pros
- Very little boilerplate — no controllers/attributes
- Great for **small projects, prototypes, microservices, serverless**
- Faster startup, lighter
- Services are injected **straight into the lambda parameters**

## ⚠️ Cons
- Large apps can get messy → group with `MapGroup()` / extension methods
- Fewer built-in conventions than MVC

## 🔧 Handy features
| Feature | Example |
|---------|---------|
| Route groups | `app.MapGroup("/api/products")` |
| Endpoint filters (.NET 7+) | `.AddEndpointFilter(...)` — see [Routing](06-Routing.md) |
| Versioning | `Asp.Versioning.Http` — see [Versioning](10-API-Versioning.md) |
| OpenAPI | `.WithOpenApi()` |

> ⚠️ `MapGet/MapPost` are **endpoints**, different from `Use/Run/Map` [middleware](02-Middleware.md).
