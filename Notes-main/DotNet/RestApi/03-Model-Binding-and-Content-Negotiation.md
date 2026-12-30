# 🎯 Model Binding & Content Negotiation

## 1️⃣ Binding source attributes — *where does the parameter come from?*

| Attribute | Source | Inferred (with `[ApiController]`) when… |
|-----------|--------|----------------------------------------|
| **`[FromRoute]`** | URL route template | parameter name **matches the route template** |
| **`[FromQuery]`** | Query string | any other **simple** parameter |
| **`[FromBody]`** | Request body (JSON/XML) | **complex object** |
| **`[FromHeader]`** | HTTP header | — (always explicit) |
| **`[FromForm]`** | Form data | — |
| **`[FromServices]`** | **DI container** | — |

```csharp
public IActionResult GetById([FromRoute] int id)      // same as just: GetById(int id)

// Header — e.g. API key / tokens / metadata
[HttpGet("validate")]
public IActionResult Validate([FromHeader(Name = "X-API-KEY")] string apiKey)
    => _apiKeyService.ValidateApiKey(apiKey) ? Ok("API Key is valid.") : Unauthorized("Invalid API Key.");

// Service — inject straight into the action
[HttpGet("{name}")]
public IActionResult GetGreeting(string name, [FromServices] IGreetingService svc)   // UI passes only `name`
    => Ok(svc.GetGreeting(name));
```

### Complex type from query string
```csharp
// Employee obj = body (inferred), search + filter = query (inferred)
Method(Employee obj, string search, string filter)

// Group query params into a class → MUST add [FromQuery], otherwise complex type is read from body
Method(Employee obj, [FromQuery] GridClass grid)    // GridClass { Search; Filter }
// Without [FromQuery]: error — GridClass can't be mapped (it tries to bind from body)
```

---

## 2️⃣ Content Negotiation 🤝

> The **process of selecting the best representation** for a response when **multiple representations** are available.

| Header | Direction | Purpose |
|--------|-----------|---------|
| **`Accept`** | Request → "I want…" | Output media type: `application/json` or `application/xml` |
| **`Content-Type`** | Request body → "I'm sending…" | **Input** media type |
| **`Content-Type`** | Response | What the server returned |

- Mismatch (client wants XML, server only supports JSON) → **`406 Not Acceptable`**.
- Unsupported input type → **`415 Unsupported Media Type`**.

### Add XML support
```csharp
builder.Services.AddControllers(config =>
{
    config.ReturnHttpNotAcceptable = true;          // 406 instead of silently using JSON
})
.AddXmlDataContractSerializerFormatters();
```

### ⚠️ Formatter order gotcha (Newtonsoft + XML)
If you call `.AddNewtonsoftJson()` **after** `.AddXmlDataContractSerializerFormatters()`, the **output formatter suddenly defaults to XML** instead of JSON.
**Fix:** add `AddNewtonsoftJson` **first**, then add XML.

```csharp
builder.Services.AddControllers()
    .AddNewtonsoftJson(o => o.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver())
    .AddXmlDataContractSerializerFormatters();      // NEWTON first, XML second
```
> Note: `application/json` also works fine for .NET Core.

---

## 🧠 Quick recall
- `[ApiController]` infers: complex → body, route-name match → route, others → query.
- `[FromServices]` = DI into action; `[FromHeader]` = headers.
- `Accept` = what I want back. `Content-Type` = what I'm sending.
- Newtonsoft before XML.
