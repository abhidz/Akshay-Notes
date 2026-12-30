# 🌐 CORS (Cross-Origin Resource Sharing)

> **One line:** A **browser** security feature that blocks web pages from calling a **different origin** unless that server explicitly allows it.

**Different origin = different domain, port, or protocol.**

```
Frontend:  https://AA.com            ← origin 1
API:       https://api.example.com   ← origin 2   → browser BLOCKS it unless API allows AA.com
```

> Without CORS rules, JS on `http://example.com` **cannot** fetch from `http://api.example.com`.

---

## 1️⃣ How it works

Server replies with headers telling the browser what's allowed:

| Header | Meaning |
|--------|---------|
| `Access-Control-Allow-Origin` | Which origins are allowed |
| `Access-Control-Allow-Methods` | Allowed HTTP methods (GET, POST…) |
| `Access-Control-Allow-Headers` | Allowed custom headers (e.g. `Authorization`) |

---

## 2️⃣ Setup in .NET

```csharp
// 1. Register policy
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAA", policy =>
        policy.WithOrigins("https://AA.com")       // frontend origin
              .AllowAnyHeader()
              .AllowAnyMethod());
});

var app = builder.Build();

// 2. Apply it (after UseRouting, before UseAuthorization)
app.UseCors("AllowAA");
```

### With cookies / auth headers
```csharp
policy.WithOrigins("https://example.com", "https://api.example.com")
      .AllowAnyHeader()
      .AllowAnyMethod()
      .AllowCredentials();     // allow cookies/headers
```

### Policy helpers
`WithOrigins(...)` · `AllowAnyOrigin()` · `AllowAnyHeader()` · `AllowAnyMethod()` · `AllowCredentials()`

> ⚠️ `AllowAnyOrigin()` **cannot be combined** with `AllowCredentials()`.
> ⚠️ Avoid `AllowAnyOrigin` in production — whitelist specific origins.

---

## 🧠 Quick recall
- CORS is enforced by the **browser**, configured on the **server**.
- Postman/curl ignore CORS — it only affects browsers.
- Order: `UseRouting` → **`UseCors`** → `UseAuthentication` → `UseAuthorization`.
