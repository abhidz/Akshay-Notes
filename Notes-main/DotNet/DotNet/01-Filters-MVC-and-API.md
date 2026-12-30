# 🎯 Filters in ASP.NET Core (MVC & API)

> **One line:** Filters let you run code **before/after** specific stages of a request — for cross-cutting concerns like auth, logging, caching, error handling.

---

## 1️⃣ The 5 filter types

| # | Filter | Interface | Runs | Typical use |
|---|--------|-----------|------|-------------|
| 1 | **Authorization** | `IAuthorizationFilter` / `IAsyncAuthorizationFilter` | First, before anything | `[Authorize]`, custom auth, short-circuit 401/403 |
| 2 | **Resource** | `IResourceFilter` | Before model binding, after authz | Caching, global request validation, short-circuit with cached response |
| 3 | **Action** | `IActionFilter` | Before/after action method | Logging, validation, modify args/result |
| 4 | **Exception** | `IExceptionFilter` | Only when an exception is thrown | Convert exceptions → structured API errors |
| 5 | **Result** | `IResultFilter` | Before/after result executes (e.g. JSON written) | Add headers, shape the response |

### ⏱️ Execution order

```
Authorization → Resource → [Model Binding] → Action → [Action Method] → Result
                                   (Exception filter wraps Action + Result stages)
```

Each has an `...Executing` (before) and `...Executed` (after) pair:

```csharp
void OnResourceExecuting(ResourceExecutingContext c);   void OnResourceExecuted(ResourceExecutedContext c);
void OnActionExecuting(ActionExecutingContext c);       void OnActionExecuted(ActionExecutedContext c);
void OnResultExecuting(ResultExecutingContext c);       void OnResultExecuted(ResultExecutedContext c);
void OnException(ExceptionContext c);
void OnAuthorization(AuthorizationFilterContext c);
```

> 🧠 **Remember:** "**A**lways **R**un **A**ctions **E**xcept **R**ejected" → **A**uthz, **R**esource, **A**ction, **E**xception, **R**esult.

---

## 2️⃣ Where can you apply a filter? (Scope)

| Level | How |
|-------|-----|
| **Action** | `[MyFilter]` on a method |
| **Controller** | `[MyFilter]` on the class |
| **Global** | `builder.Services.AddControllers(o => o.Filters.Add<MyFilter>())` |

---

## 3️⃣ Three ways to attach a filter

| Way | DI support? | Registration needed? | Extra ctor args? |
|-----|:-----------:|:--------------------:|:----------------:|
| **Plain attribute** `[LogAction]` | ❌ No | ❌ No | Only compile-time constants |
| **`[ServiceFilter]`** | ✅ Yes | ✅ **Yes** (`AddScoped<T>()`) | ❌ No (DI only) |
| **`[TypeFilter]`** | ✅ Yes | ❌ No | ✅ **Yes** (`Arguments = ...`) |

### Example

```csharp
// Filter needs ILogger (DI) + a custom string (manual)
public class LoggingFilterA : IActionFilter
{
    private readonly ILogger<LoggingFilterA> _logger;
    private readonly string _msg;

    public LoggingFilterA(ILogger<LoggingFilterA> logger, string customMessage)
    {
        _logger = logger;
        _msg = customMessage;
    }

    public void OnActionExecuting(ActionExecutingContext ctx) => _logger.LogInformation("Before: {m}", _msg);
    public void OnActionExecuted(ActionExecutedContext ctx)   => _logger.LogInformation("After");
}

// TypeFilter → DI + extra arg, NO registration
[TypeFilter(typeof(LoggingFilterA), Arguments = new object[] { "This is a custom message" })]
public IActionResult A() => Ok();

// ServiceFilter → MUST register first
builder.Services.AddScoped<LoggingFilterB>();

[ServiceFilter(typeof(LoggingFilterB))]
public IActionResult B() => Ok();
```

> ⚠️ A plain `[LoggingFilter]` attribute is created by the framework with `new` → **it cannot take DI services** in its constructor. That's exactly why `ServiceFilter` / `TypeFilter` exist.

---

## 4️⃣ Base classes you can inherit

- `ActionFilterAttribute` → action + result filter in one class
- `ResultFilterAttribute` → result filters
- `ExceptionFilterAttribute` → exception filters
- `[Authorize]` → built-in authorization filter

---

## 5️⃣ Are MVC and API filters the same? 🤔

**Mostly yes — same pipeline, different output.**

| | MVC | Web API |
|---|-----|---------|
| Returns | Views (HTML) | JSON / XML |
| Result filter modifies | the rendered view | the serialized response |
| Exception filter | usually redirect to error page | return `ProblemDetails` / JSON |
| Resource filters | rarely used | common (global validation, caching) |
| `IActionConstraint` | — | used for [API version selection](10-API-Versioning.md) |

- In ASP.NET Core both are the **same framework** — `ActionFilterAttribute` works in both.
- Old **ASP.NET MVC (non-Core)**: no DI for filters, no `Startup` registration → only attributes.

---

## ✅ Quick recall

- Need DI **and** no extra args → `ServiceFilter` (register it!)
- Need DI **and** extra args → `TypeFilter`
- Global validation / caching early → **Resource filter**
- Turn exceptions into JSON → **Exception filter** (or better: [middleware](13-Exception-Handling.md))
- Example real use: **rate limiting** specific endpoints.
