# 🩹 PATCH & JSON Patch

> **PATCH** = **partial update** of a resource using a **`JsonPatchDocument`** (a list of operations). Contrast: **PUT** = full **replacement**.

## 1️⃣ Operations (RFC 6902)

| Op | Meaning |
|----|---------|
| **add** | Add a property/array item |
| **remove** | Remove a property |
| **replace** | Replace a value |
| **copy** | Copy a value from one path to another |
| **move** | Move a value |
| **test** | Check that value at path **equals** specified value (conditional patch) |

```json
[
  { "op": "replace", "path": "/foo", "value": "boo" },
  { "op": "add",     "path": "/hello", "value": ["world"] },
  { "op": "remove",  "path": "/baz" }
]
```
When calling from JS: **`Content-Type: application/json-patch+json`**.

---

## 2️⃣ Implementing in ASP.NET Core

```csharp
// Package: Microsoft.AspNetCore.JsonPatch + Microsoft.AspNetCore.Mvc.NewtonsoftJson
builder.Services.AddControllers().AddNewtonsoftJson(setup =>
{
    setup.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver();
});

[HttpPatch("{id}")]
public IActionResult Patch(int id, JsonPatchDocument<EmployeeDto> patchDocument)
{
    var dtoFromDb = _repo.GetById(id);
    patchDocument.ApplyTo(dtoFromDb);          // apply operations
    // validate + save
    return NoContent();
}
```
> **Use Newtonsoft for JsonPatch** — `System.Text.Json` doesn't support it as fully (not as advanced).
> Remember the [Newtonsoft + XML order gotcha](03-Model-Binding-and-Content-Negotiation.md).

---

## 3️⃣ ⚠️ Validation with PATCH

A PATCH DTO is **partial** (not all values present), so you **can't validate in the controller** with model validation as usual.

**Crux:** validate the **model in the service layer** after applying the patch (validation should run **before hitting the database** anyway).

```csharp
public (User, List<string>) PatchUser(int id, JsonPatchDocument<User> patchDoc,
                                      IObjectModelValidator validator, ActionContext actionContext)
{
    var user = _repo.Get(id);
    patchDoc.ApplyTo(user);

    var modelState = new ModelStateDictionary();
    validator.Validate(actionContext, modelState, string.Empty, user);   // run data-annotation rules
    var errors = modelState.Values.SelectMany(v => v.Errors.Select(e => e.ErrorMessage)).ToList();
    return (user, errors);
}
```

---

## 🧠 Quick recall
- PATCH = partial, `JsonPatchDocument<T>`, ops: add/remove/replace/copy/move/test.
- Needs **Newtonsoft**.
- Not idempotent in general; validate after `ApplyTo`.
