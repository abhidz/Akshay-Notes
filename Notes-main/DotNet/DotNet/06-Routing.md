# 🧭 Routing in ASP.NET Core

> **One line:** Routing maps an incoming **URL + HTTP method** to an **endpoint** (controller action, Razor Page, minimal API).

Example: `GET /products` → `ProductsController.GetAll()`

---

## 1️⃣ Endpoint Routing (ASP.NET Core 3.0+) — two steps

| Step | Middleware | What it does |
|------|-----------|--------------|
| **Match** | `UseRouting()` | Matches request to an endpoint by template + HTTP method. Stores the match in `HttpContext`. **Does not execute it.** |
| **Execute** | `UseEndpoints()` | Invokes the matched endpoint |

```
Request → UseRouting (pick endpoint) → [Auth, CORS, your middleware] → UseEndpoints (run it)
```

> 📌 All middleware that needs to know the endpoint (CORS, auth) must sit **between** `UseRouting` and `UseEndpoints`.
> Routing happens **before** authentication/authorization.

```csharp
app.UseRouting();
app.UseAuthorization();
app.UseEndpoints(endpoints =>
{
    endpoints.MapControllerRoute(
        name: "default",
        pattern: "{controller=Home}/{action=Index}/{id?}");
});
```

### 🆕 .NET 6+ (WebApplication)
`UseRouting()` / `UseEndpoints()` are **implicit**. Custom middleware goes **before** `app.MapControllers()`:

```csharp
app.UseCustomMiddleware();
app.MapControllers();
app.MapControllerRoute(name: "default", pattern: "{controller=Home}/{action=Index}/{id?}");
```

---

## 2️⃣ Two styles

### Conventional (MVC views)
```csharp
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");
```

### Attribute routing (APIs) ⭐
```csharp
[ApiController]
[Route("api/[controller]")]            // → api/products
public class ProductsController : ControllerBase
{
    [HttpGet("{id:int}")]              // → api/products/5   (constraint: int)
    public IActionResult Get(int id) => Ok();
}
```

| Item | Example |
|------|---------|
| Token | `[controller]`, `[action]` |
| Constraint | `{id:int}`, `{name:alpha}`, `{id:guid}` |
| Optional | `{id?}` |
| Default | `{controller=Home}` |
| Versioned | `api/v1/[controller]` |

---

## 3️⃣ Areas — organize into sections

```csharp
[Area("Admin")]
[Route("Admin/[controller]/[action]")]
public class DashboardController : Controller
{
    public IActionResult Index() => View();
}
```

## 4️⃣ Related
- `MapControllers()` → attribute-routed controllers
- `MapGet / MapPost` → minimal API endpoints ([Minimal APIs](16-Minimal-APIs.md))
- **Endpoint Filters** (.NET 7+) → pre/post-processing on specific minimal-API endpoints:
```csharp
app.MapGet("/api/products", () => "Products")
   .AddEndpointFilter(async (ctx, next) =>
   {
       Console.WriteLine("Before");
       var result = await next(ctx);
       Console.WriteLine("After");
       return result;
   });
```
- Version APIs using route / query / header → [API Versioning](10-API-Versioning.md)

---

## 🧠 Quick recall
- `UseRouting` = **find** it. `UseEndpoints` = **run** it.
- Auth/CORS go **between** the two.
- .NET 6+ → just `MapControllers()`.
