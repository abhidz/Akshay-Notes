# 2. Demo.Api: JWT Validation

Back to [1_Overview-And-Flow.md](1_Overview-And-Flow.md).

Code: [Program.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs), [appsettings.json](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/appsettings.json), [WhoAmIController.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/WhoAmIController.cs).

---

## 1. What

The API accepts a request only if its `Authorization: Bearer <access token>` is a valid JWT from our Keycloak, meant for this API.

## 2. Why

Keycloak issues tokens, the API only verifies them. Without verification, anyone could send any token.

---

## 3. Code

[Program.cs#L21-L29](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L21-L29):

```csharp
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["Auth:Authority"];
        options.Audience = builder.Configuration["Auth:Audience"];
        options.RequireHttpsMetadata = false; // sandbox Keycloak is plain HTTP
        options.MapInboundClaims = false;     // keep claim names as in the token
    });
```

`appsettings.json`:

```json
"Auth": {
  "Authority": "http://localhost:8180/realms/ecommerce",
  "Audience": "ec-api"
}
```

Pipeline order ([Program.cs#L60-L63](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L60-L63)): `UseCors`, then `UseAuthentication`, then `UseAuthorization`.

| Setting | Why |
|---|---|
| `Authority` | The `iss` must match this. Also where the API finds Keycloak's public keys |
| `Audience` | Token `aud` must contain `ec-api`, so tokens meant for other services are rejected |
| `RequireHttpsMetadata = false` | Sandbox Keycloak is HTTP. Keep `true` in production |
| `MapInboundClaims = false` | Otherwise .NET renames claims (`sub` becomes a long URI). We want names exactly as in the token |

Config practice: non-secret defaults in `appsettings.json`, per-environment values via env vars or `appsettings.{Env}.json`, secrets in Key Vault / Secrets Manager.

---

## 4. What the API checks on every request

| Check | Fails with |
|---|---|
| Signature valid (Keycloak public key) | 401 |
| `iss` equals Authority | 401 |
| `aud` contains `ec-api` | 401 |
| Not expired (`exp`) | 401, header `error="invalid_token"`, `The token expired at ...` |

## 5. How the signature check works (public keys)

Keycloak publishes its public keys at `/realms/ecommerce/protocol/openid-connect/certs` (JWKS).

1. On first use the API reads `Authority/.well-known/openid-configuration` and gets `jwks_uri`.
2. It downloads the keys once and **caches** them.
3. Every request is verified **locally** with the cached key. Not a Keycloak call per request.
4. The token header has a `kid`. The API picks the key with the same `kid`. If the `kid` is unknown (key rotation), it re-fetches the keys.

In the JWKS response there are two keys: `use: sig` (`RS256`, signs tokens, used by us) and `use: enc` (`RSA-OAEP`, for encrypted tokens, not used). Only Keycloak has the private key, so only Keycloak can issue tokens.

---

## 6. `/whoami`

`[Authorize]` controller that echoes `IsAuthenticated` and all claims. Used to prove the token arrived and to read claim names.

---

## 7. CORS and HTTPS redirection (problem we hit)

Angular (`:4200`) calls the API (`:5169`): different origin, so the browser sends a **preflight** `OPTIONS` first.

First attempt failed: `OPTIONS /whoami` returned `307 Temporary Redirect`. Cause: `app.UseHttpsRedirection()` redirected to `https://localhost:7297`, and browsers do not follow redirects on a preflight.

Fix: removed `UseHttpsRedirection()` for the sandbox and used the `http` launch profile. In production, TLS ends at the gateway or load balancer.

CORS ([Program.cs#L41-L47](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L41-L47)):

```csharp
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy => policy
        .WithOrigins(builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>() ?? [])
        .AllowAnyHeader()
        .AllowAnyMethod());
});
```

Allowed origins live in `appsettings.json` (`Cors:AllowedOrigins`: `http://localhost:4200`). Working result: `OPTIONS` 204 then `GET` 200.
