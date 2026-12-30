# 🔢 API Versioning

> **One line:** Manage multiple versions of your API so you can add features **without breaking existing clients**.

## 1️⃣ What counts as a *breaking change*?
- Removing or renaming APIs / parameters
- Changing the **response contract** (structure)
- Changing the **behavior** of existing APIs
- Changing **error codes**

If you change response structure, old clients may fail to parse it → version it.

---

## 2️⃣ Versioning styles

| Style | Example |
|-------|---------|
| **URL segment** (URI) | `/api/v1/products`, `/api/v2/products` |
| **Query string** (default reader) | `/api/products?api-version=2.0` |
| **Header** | `X-Api-Version: 1` or `Accept: application/vnd.myapi.v1+json` |

> Can't change URLs of an existing API? → use **query string / header** versioning.

---

## 3️⃣ Setup

**Packages**
```
Asp.Versioning.Mvc               # controllers
Asp.Versioning.Http              # minimal APIs
Asp.Versioning.Mvc.ApiExplorer   # Swagger integration
```
(Older: `Microsoft.AspNetCore.Mvc.Versioning`)

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);          // default version
    options.AssumeDefaultVersionWhenUnspecified = true;        // use default if none given
    options.ReportApiVersions = true;                          // adds api-supported-versions header

    options.ApiVersionReader = ApiVersionReader.Combine(       // how to read the version
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"));
})
.AddMvc()                                                      // needed for controllers
.AddApiExplorer(o =>
{
    o.GroupNameFormat = "'v'V";
    o.SubstituteApiVersionInUrl = true;
});
```

## 4️⃣ Use on controllers

```csharp
[ApiController]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeeController : ControllerBase
{
    [HttpPost, MapToApiVersion("1.0")]
    public IActionResult CreateEmployeeV1(EmployeeV1Dto dto) => Created("", dto);

    [HttpPost, MapToApiVersion("2.0")]
    public IActionResult CreateEmployeeV2(EmployeeV2Dto dto) => Created("", dto);
}
```
Method-level `[MapToApiVersion]` **overrides** the controller version for that method.

---

## 5️⃣ DTO strategy — ⭐ inherit, don't modify

You add `NewProperty` in v2. **Don't** add it to the existing v1 DTO (it leaks into v1 responses).

```csharp
public class EmployeeV1Dto { public string Name { get; set; } public int Age { get; set; } }

public class EmployeeV2Dto : EmployeeV1Dto     // ✅ inherits v1
{
    public string NewProperty { get; set; }
}
```

**Why inheritance is best:**
- v1 consumers keep using `EmployeeV1Dto` — never see the new field.
- v2 consumers get `EmployeeV2Dto`.
- Code stays clean & backward-compatible.
- Adding to the existing DTO would affect **all** versions.

### 🔚 Lifecycle of a version
1. Keep v1 + v2 for a **transition period**.
2. Mark v1 `[Obsolete]` / `deprecated: true` → warns consumers.
3. When everyone uses v2 → **move `NewProperty` into the base DTO** (no separate DTOs needed).
4. **Remove v1** when no longer used; optionally rename v2 endpoints to drop explicit versioning.

---

## 6️⃣ `IActionConstraint` — custom version selection

For complex action-selection logic beyond default versioning:

```csharp
public class ApiVersionConstraint : IActionConstraint
{
    private readonly string _version;
    public ApiVersionConstraint(string version) => _version = version;

    public int Order => 0;

    public bool Accept(ActionConstraintContext context)
    {
        var v = context.RouteContext.HttpContext.Request.Query["api-version"];
        return string.Equals(v, _version, StringComparison.OrdinalIgnoreCase);
    }
}
```
(Wrapped in an attribute `[ApiVersionConstraint("1.0")]`)

- `/api/values?api-version=1.0` → `GetV1`
- `/api/values?api-version=2.0` → `GetV2`

> Use when you need **non-standard action selection**. Only in REST API Core, not classic MVC. Also lets you restrict actions by any custom logic.

---

## 🧠 Quick recall
| Q | A |
|---|---|
| Default reader? | `QueryStringApiVersionReader` |
| Safe way to add a field? | New DTO inheriting old one |
| Need to advertise versions? | `ReportApiVersions = true` |
| Retire a version? | Deprecate → wait → remove |
