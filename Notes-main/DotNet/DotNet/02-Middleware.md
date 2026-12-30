# 🚦 Middleware in ASP.NET Core

> **One line:** Middleware = components chained in a **pipeline**. Each one can inspect/modify the request, **pass it on**, or **short-circuit** and return a response.

```
Request → [M1] → [M2] → [M3 terminal] 
Response ← [M1] ← [M2] ←
```

Each middleware runs code **before** `next()` (request path) and **after** `next()` (response path).

---

## 1️⃣ `Use` vs `Run` vs `Map`

| Method | What it does | Calls next? | Use case |
|--------|--------------|:-----------:|----------|
| **`app.Use`** | Adds middleware | ✅ via `await next()` | Logging, headers, auth |
| **`app.Run`** | **Terminal** middleware — ends pipeline | ❌ no `next` param | Final handler |
| **`app.Map`** | **Branches** the pipeline by URL path | — | `/admin`, `/health` branches |

> All three are used **only to configure the HTTP pipeline**.
> ⚠️ `app.MapGet / MapPost` are **different** — they are Minimal API endpoints.

---

## 2️⃣ `app.Use` — with delegation

```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("Before next middleware");   // request path
    await next();                                   // pass control
    Console.WriteLine("After next middleware");    // response path
});
```

**If you forget `await next()`** → pipeline stops, downstream middleware (incl. `app.Run`) never runs.

## 3️⃣ `app.Run` — terminal

```csharp
app.Run(async context =>                        // NOTE: no `next` parameter
{
    await context.Response.WriteAsync("Hello from terminal middleware!");
});
```

- Never calls subsequent middleware.
- **Must be last** — anything registered after is unreachable.
- `await next()` works in `Use`, **not** in `Run`.

### 🧪 Classic interview question

```csharp
app.Use(async (ctx, next) => { await ctx.Response.WriteAsync("M1 Before<br>"); await next(); await ctx.Response.WriteAsync("M1 After<br>"); });
app.Use(async (ctx, next) => { await ctx.Response.WriteAsync("M2 Before<br>"); await next(); await ctx.Response.WriteAsync("M2 After<br>"); });
app.Run(async ctx => await ctx.Response.WriteAsync("Terminal (Run)<br>"));
```

**Output order:** `M1 Before → M2 Before → Terminal → M2 After → M1 After`

> Comment out `app.Run` → pipeline falls off the end → still returns (404 / empty), but "After" parts print in **reverse** order.

---

## 4️⃣ `app.Map` — branch by path

```csharp
app.Map("/maptest", HandleTest);

static void HandleTest(IApplicationBuilder app)
{
    app.Run(async ctx => await ctx.Response.WriteAsync("map called"));
}
```

- Request to `/maptest` → runs **only** that branch.
- Middleware inside a branch is **isolated** to it.
- Each branch can have its **own** pipeline (routing, endpoints…).

### Advanced: different DI per branch (hack, ⚠️ not recommended)

```csharp
app.Map("/branch1", branchApp =>
{
    var branchServices = new ServiceCollection();
    branchServices.AddScoped<IMessageService, Branch1MessageService>();
    var sp = branchServices.BuildServiceProvider();

    branchApp.Use(async (ctx, next) =>
    {
        ctx.RequestServices = sp;     // override DI for this branch
        await next();
    });
});
```

`app.Map` **by itself does NOT give a separate DI container** — the above is a technical hack.

---

## 5️⃣ Custom middleware class (reusable) ✨

```csharp
public class CustomSecurityHeadersMiddleware
{
    private readonly RequestDelegate _next;
    public CustomSecurityHeadersMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var headers = context.Response.Headers;
        headers["X-Content-Type-Options"]   = "nosniff";
        headers["Content-Security-Policy"]  = "default-src 'self'; frame-ancestors 'none';";
        await _next(context);
    }
}

// Register
app.UseMiddleware<CustomSecurityHeadersMiddleware>();
```

> ⚠️ A custom middleware does **nothing** until registered with `UseMiddleware<T>()`.
> ⚠️ Registering a class **without** `Invoke`/`InvokeAsync` compiles fine but throws at **runtime**:
> *"No public 'Invoke' or 'InvokeAsync' method found for middleware of type …"*

---

## 6️⃣ Built-in middleware (typical order!) 📋

```csharp
app.UseExceptionHandler("/error");   // 1. Error handling (outermost)
app.UseHttpsRedirection();           // 2. HTTPS
app.UseStaticFiles();                // 3. Static files
app.UseRouting();                    // 4. Match endpoint
app.UseCors("MyPolicy");             // 5. CORS (after routing, before auth)
app.UseAuthentication();             // 6. WHO are you?   ← before authorization
app.UseAuthorization();              // 7. WHAT can you do?
app.UseCustomMiddleware();           // 8. your own
app.MapControllers();                // 9. Endpoints (last)
```

> 🧠 **Order matters!** Authentication **before** Authorization. Exception handler **first**. Endpoints **last**.
> Custom middleware goes **after** built-in ones (routing/auth) and **before** `MapControllers()`.

---

## ✅ Quick recall

| Question | Answer |
|----------|--------|
| Which can short-circuit? | All of them; `Run` always does |
| `Run` vs `Use`? | `Run` = terminal (no next); `Use` = can continue |
| `Map` for? | Path-based branches |
| Middleware order wrong → ? | Auth bypassed, CORS fails, static files not served… |
| Where does config go? | In `Program.cs` (.NET 6+) or `Configure()` (older) |
