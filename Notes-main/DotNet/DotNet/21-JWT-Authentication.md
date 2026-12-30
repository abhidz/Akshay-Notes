# 🔐 JWT Authentication in .NET Core API

> **JWT (JSON Web Token)** = **stateless** authentication token used to secure APIs. Server doesn't store sessions.

## 1️⃣ Structure — 3 parts

```
HEADER . PAYLOAD . SIGNATURE
```

| Part | Content |
|------|---------|
| **Header** | Metadata: type, algorithm |
| **Payload** | User **claims**, role, expiry |
| **Signature** | HMACSHA256 of header+payload with a secret → validates integrity |

> Payload is **encoded, not encrypted** — never put secrets in it.

## 2️⃣ Access Token vs Refresh Token

| | Access Token | Refresh Token |
|---|--------------|---------------|
| Lifetime | **Short-lived** | **Long-lived** |
| Purpose | Call the API | Issue **new** access tokens |
| Sent | Header: `Authorization: Bearer <token>` | Only to the refresh endpoint |
| Stored | Memory | **Securely** — DB / **HttpOnly cookie** |

- **Basic flow:** only an Access Token is issued at login.
- **Refreshable flow:** both tokens issued → seamless re-authentication without logging in again.
- Which one to use depends on the system design.

## 3️⃣ Setup (production-ready sketch)

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o => o.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true, ValidateAudience = true,
        ValidateLifetime = true, ValidateIssuerSigningKey = true,
        ValidIssuer = cfg["Jwt:Issuer"], ValidAudience = cfg["Jwt:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(cfg["Jwt:Key"]!))
    });

app.UseAuthentication();   // before
app.UseAuthorization();    // after
```

## ✅ Best practices
- Use **HttpOnly cookies** instead of `localStorage` in real apps (XSS-safe).
- Keep access tokens **short-lived**.
- Keep the signing key in a secret store (Key Vault), never in source.
- Always **HTTPS**.
