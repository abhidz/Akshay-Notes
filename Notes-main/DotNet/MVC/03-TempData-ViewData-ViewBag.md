# 📦 TempData vs ViewData vs ViewBag

| | **ViewData** | **ViewBag** | **TempData** |
|---|--------------|-------------|--------------|
| Type | **Dictionary** (`ViewData["Key"]`) | **Dynamic** wrapper around ViewData | Dictionary, stored in **session/cookie** |
| Typecasting | Needed for complex types | **Not needed** (cleaner syntax) | Needed |
| Lifetime | **Current request only** | Current request only | **Next HTTP request** (then auto-deleted after reading) |
| Survives redirect? | ❌ | ❌ | ✅ |
| Use for | Small data controller → view | Same, with nicer syntax | **Flash messages**, data across redirects |

> **Why not always use ViewBag?** *ViewBag is just a dynamic wrapper around ViewData* — internally they behave the same. ViewBag is more readable and needs no casting (but no compile-time safety).

## TempData example — one-time notification
```csharp
public IActionResult SubmitForm()
{
    TempData["SuccessMessage"] = "Order placed successfully!";
    return RedirectToAction("OrderConfirmation");
}

public IActionResult OrderConfirmation()
{
    ViewBag.Message = TempData["SuccessMessage"];     // read → removed afterwards
    return View();
}
```
Since ViewData is request-scoped, **it doesn't persist after redirects** — TempData does.

## `Peek()` vs `Keep()` ⭐

| Method | Behavior |
|--------|----------|
| **`TempData["key"]`** | Reads, then **marks for deletion** |
| **`Peek("key")`** | **Reads without removing** → still available next request (**no need for `Keep()`**) |
| **`Keep("key")`** | After a normal read, **retains** it for the next request |

```csharp
TempData["Message"] = "Hello, World!";

string msg1 = TempData.Peek("Message") as string;      // read, NOT removed

string msg2 = TempData["Message"] as string;           // read normally
TempData.Keep("Message");                              // …but keep it for the next request
```

## 🧠 Quick recall
- **ViewData/ViewBag → this request. TempData → next request.**
- `Peek` = read without removing. `Keep` = retain after reading.
- Don't use any of them in REST APIs (no views).
