# 🛡️ Exception Handling (Global)

> **One line:** Centralize error handling in **middleware** instead of scattering `try/catch` everywhere.

---

## 1️⃣ Global handler with `UseExceptionHandler`

```csharp
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var exception = context.Features.Get<IExceptionHandlerFeature>()?.Error;

        context.Response.StatusCode  = StatusCodes.Status500InternalServerError;
        context.Response.ContentType = "application/json";

        var errorResponse = new
        {
            Message = "An unexpected error occurred.",
            Detail  = exception?.Message            // ⚠️ hide in production!
        };

        await context.Response.WriteAsJsonAsync(errorResponse);
    });
});
```

- Register it **first** (outermost) in the pipeline so it catches everything after it.
- Dev only: `app.UseDeveloperExceptionPage()` (shows stack trace).

## 2️⃣ Options compared

| Approach | Scope | Notes |
|----------|-------|-------|
| `try/catch` | Local | Use only for recoverable, expected errors |
| **Exception middleware** (`UseExceptionHandler`) | Whole app | ✅ Recommended |
| **Exception Filter** (`IExceptionFilter`) | MVC/API actions only | Doesn't see errors outside MVC (e.g. in middleware) |
| **`IExceptionHandler`** (.NET 8+) | Whole app | Modern, DI-friendly typed handler |
| **`ProblemDetails`** (RFC 7807) | Response format | Standard error JSON shape |

## 3️⃣ Best practices ✅
- Return **consistent** error JSON (ideally `ProblemDetails`).
- **Never** leak stack traces / internal messages to clients in production.
- **Log** the exception (Serilog etc.) with a correlation ID.
- Map domain exceptions → status codes (404, 400, 409…), unknown → 500.

---

## 🧠 Quick recall
- Global errors → **middleware** first in pipeline.
- Exception filter only catches errors from the **MVC pipeline**.
- Related: [Filters](01-Filters-MVC-and-API.md), [Middleware](02-Middleware.md).
