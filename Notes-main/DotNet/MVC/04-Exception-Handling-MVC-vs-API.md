# 🛡️ Exception Handling — MVC vs API

> **MVC** handles exceptions via filters / `Application_Error` / `OnException()` and mostly **redirects to error views**.
> **API** handles them via **middleware** (or `IExceptionFilter`) and returns **structured JSON**.
> **Middleware-based handling is best for APIs; filters work well for MVC.**

| | **MVC Controllers** | **API Controllers** |
|---|---------------------|---------------------|
| Result | **Error page (HTML)** | **JSON** response |
| Typical tool | `HandleError`, exception filter, `Application_Error` | **`UseExceptionHandler` middleware**, `IExceptionFilter`, ProblemDetails |

---

## 1️⃣ MVC options (classic)

| # | Approach | Use case | Drawback |
|---|----------|----------|----------|
| 1 | **`OnException()` in controller** | Handle at **controller level** | Doesn't cover all controllers |
| 2 | **`[HandleError(View = "CustomError")]`** (global or per controller/action) | Unhandled exceptions at MVC filter level | Works only for unhandled exceptions; **won't work for Web API** |
| 3 | **Custom exception filter** (`IExceptionFilter`) ⭐ *best for MVC* | Centralized handling for **all controllers** | |
| 4 | **`Application_Error`** in `Global.asax` | Log & handle **all unhandled exceptions globally** | Not structured; manual logging & redirection |

```csharp
// 1) Per controller
protected override void OnException(ExceptionContext filterContext)
{
    filterContext.ExceptionHandled = true;
    filterContext.Result = new ViewResult { ViewName = "Error" };
}

// 3) Custom filter (global)
public class GlobalExceptionFilter : FilterAttribute, IExceptionFilter
{
    public void OnException(ExceptionContext filterContext)
    {
        filterContext.ExceptionHandled = true;
        filterContext.Result = new ViewResult { ViewName = "Error" };
    }
}

// 4) Global.asax
protected void Application_Error()
{
    Exception ex = Server.GetLastError();
    Response.Redirect("~/Error");
}
```

---

## 2️⃣ API options ✅

### a) Middleware (best — global)
```csharp
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        context.Response.StatusCode = (int)HttpStatusCode.InternalServerError;
        await context.Response.WriteAsync("Something went wrong!");
    });
});
```
✅ Best approach for handling exceptions globally in APIs · consistent error responses.

### b) Exception filter (`IExceptionFilter`)
```csharp
public class ApiExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        context.Result = new ObjectResult("Something went wrong") { StatusCode = 500 };
        context.ExceptionHandled = true;
    }
}
```
Returns a structured JSON response instead of redirecting.

### c) Custom error controller
```csharp
[ApiController]
public class ErrorController : ControllerBase
{
    [Route("/error")]
    public IActionResult HandleError() => Problem("An unexpected error occurred");
}
// app.UseExceptionHandler("/error");
```
Typically use **global exception handling via middleware** (`UseExceptionHandler` or `UseProblemDetails`).

→ Full guide: [Exception Handling](../DotNet/13-Exception-Handling.md) · [API errors](../RestApi/07-Response-Types-and-Error-Handling.md).

## 🧠 Quick recall
- MVC → error **view**; API → **JSON**.
- API best → **middleware** first in pipeline.
