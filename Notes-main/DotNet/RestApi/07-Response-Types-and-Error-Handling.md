# 📦 API Response Types & Error Handling

## 1️⃣ Controller return types

| Return type | Typed? | Can return any status code? | Swagger docs |
|-------------|:------:|:---------------------------:|--------------|
| **Specific type** (`Customer`, `List<Employee>`, primitives, `string`, collections, complex types, `IEnumerable`, `IAsyncEnumerable`) | ✅ Strongly typed | ❌ Not directly (no other response codes) | Infers type, but **no response codes** |
| **`IActionResult`** | ❌ Not strongly typed | ✅ Yes, via helpers (`NotFound()`, `BadRequest()`…) | ❗ Need `[ProducesResponseType]` attributes |
| **`ActionResult<T>`** ⭐ **BEST** | ✅ Typed **+** flexible | ✅ Yes | ✅ Swagger support **without** attribute (type inferred) |

```csharp
[ProducesResponseType(StatusCodes.Status201Created, Type = typeof(AuthorDto))]   // for IActionResult
```
- With **`ActionResult<T>`**: consistent return type for the method; works with built-in helper methods; **no need for `[ProducesResponseType]`** for the body type (still add for error codes in docs).
- Can return **raw data** (string / JSON), object **and** helper.

### Minimal API equivalents
`Results.Ok`, `Results.NotFound`, `Results.BadRequest`, `Results.NoContent`, `Results.Problem`, `Results.Bytes`…

```csharp
app.MapDelete("/authors/{id}", (int id) => { /* delete */ return Results.NoContent(); });
```

---

## 2️⃣ Error handling

### ❌ Problem: unhandled exceptions
When an exception isn't handled, the **developer exception page shows the stack trace** to the client → **security risk**.

### ✅ Solutions
1. **Production error handler** — default exception handler, route `/error`:
```csharp
if (app.Environment.IsDevelopment()) app.UseDeveloperExceptionPage();
else app.UseExceptionHandler("/error");
```
2. **`UseExceptionHandler` with inline delegate**:
```csharp
app.UseExceptionHandler(appBuilder =>
{
    appBuilder.Run(async context =>
    {
        context.Response.StatusCode = 500;
        await context.Response.WriteAsync("fail");      // generic, no internals
    });
});
```
3. Return **ProblemDetails** (RFC 7807) — `Results.Problem()`.

### Rules
- **Keep error shape consistent.**
- ❌ **Never use 2xx for error responses.**
- **500** = API failed to return a response to a **valid** request (availability).
- **400-level** = client's fault (not about availability).
- Don't expose internal details (stack traces, DB info).
→ see also [Exception Handling](../DotNet/13-Exception-Handling.md).

---

## 🧠 Quick recall
- **`ActionResult<T>`** = best (typed + status codes + Swagger).
- `IActionResult` needs `[ProducesResponseType]`.
- Prod: `UseExceptionHandler`, never leak stack traces.
