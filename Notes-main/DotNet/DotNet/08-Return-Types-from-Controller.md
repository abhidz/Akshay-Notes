# 📤 Return Types from a Controller

> Pick the return type based on how flexible vs. how well-documented you want your action to be.

| Return type | What | When |
|-------------|------|------|
| **Specific type** (`string`, `int`, `List<T>`, object) | Auto-serialized to JSON | Simple, always one result |
| **`IActionResult`** | Any HTTP result (`Ok`, `NotFound`, `Redirect`…) | Multiple possible responses |
| **`ActionResult<T>`** ⭐ | Strong type **+** HTTP flexibility | **Best for APIs** — Swagger/OpenAPI knows the body type |

---

## 1️⃣ Specific type
```csharp
public List<Product> GetAll() => _repo.GetAll();     // always 200 + JSON
```

## 2️⃣ `IActionResult`
```csharp
public IActionResult GetProduct(int id)
{
    var product = _repository.GetProduct(id);
    if (product == null) return NotFound();          // 404
    return Ok(product);                              // 200 + data
}
```

## 3️⃣ `ActionResult<T>` ⭐
```csharp
public ActionResult<Product> GetProduct(int id)
{
    var product = _repository.GetProduct(id);
    if (product == null) return NotFound();
    return product;                                  // implicit 200
}
```
Combines **strong typing (T)** with **proper HTTP codes** → better OpenAPI/Swagger docs.

---

## 4️⃣ Common result helpers

| Helper | Result |
|--------|--------|
| `Ok(obj)` | 200 + JSON |
| `Created(...)` / `CreatedAtAction(...)` | 201 |
| `NoContent()` | 204 |
| `BadRequest()` | 400 |
| `NotFound()` | 404 |
| `Json(obj)` | Serializes object to JSON |
| `Content("Hello", "text/plain")` | Raw text |
| `File(...)` | File download (PDF, image) |
| `RedirectToAction("Index", "Home")` | Redirect to another action |
| `Redirect("https://example.com")` | Redirect to URL |

```csharp
public IActionResult RedirectExample()          => Redirect("https://example.com");
public IActionResult RedirectToActionExample()  => RedirectToAction("Index", "Home");
```

---

## 🧠 Quick recall
- **One possible response** → return the type directly.
- **Multiple responses** → `IActionResult`.
- **API + docs** → `ActionResult<T>` ✅
