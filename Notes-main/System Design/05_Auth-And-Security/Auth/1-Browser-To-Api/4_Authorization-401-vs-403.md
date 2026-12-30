# 4. Authorization: Scope and Role Policies (401 vs 403)

Back to [1_Overview-And-Flow.md](1_Overview-And-Flow.md). Next: [6_Case-Write-And-Ownership.md](6_Case-Write-And-Ownership.md) (the case.write scope and the per-case ownership rule, built on top of this note).

Code: [Auth/AuthClaims.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/AuthClaims.cs), [Auth/KeycloakClaimsTransformation.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/KeycloakClaimsTransformation.cs), [Controllers/PolicyDemoController.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/PolicyDemoController.cs), [Controllers/CasesController.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs), [Program.cs#L31-L39](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L31-L39).

---

## 1. What and why

A valid token only proves identity. We still need "may this user and this app do this?".

| Code | Meaning |
|---|---|
| **401** | I don't know who you are: no token, bad token, expired token |
| **403** | I know who you are, but you are not allowed |

| Check | Answers | Source in token |
|---|---|---|
| Scope `case.read` | What may this **app** do for the user? | `scope` |
| Role `admin` | What **kind of user** is this? | `realm_access.roles` |

---

## 2. Why a claims transformation

Keycloak's token shape is awkward for policies:

- `scope` is **one space-separated string**.
- Roles are **nested JSON**: `realm_access.roles`.

[KeycloakClaimsTransformation](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/KeycloakClaimsTransformation.cs#L14) (`IClaimsTransformation`) flattens them:

| From token | To claim |
|---|---|
| `scope` (string) | one `ec_scope` claim per scope |
| `realm_access.roles` (JSON) | one `ec_role` claim per role |
| `sub` | `ec_user_id` |

Policies read only `ec_*` claims, so changing the identity provider later only touches this class. The transform is idempotent because it can run more than once per request ([L23](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/KeycloakClaimsTransformation.cs#L23)).

Claim and policy names are constants in `AuthClaims.cs` (`ec_user_id`, `ec_scope`, `ec_role`, `CaseRead`, `AdminOnly`).

---

## 3. Registration and endpoints

[Program.cs#L31-L39](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L31-L39) (the first two policies are the ones from this note; `CaseWrite` and `CaseOwner` were added later, see [note 6](6_Case-Write-And-Ownership.md)):

```csharp
builder.Services.AddTransient<IClaimsTransformation, KeycloakClaimsTransformation>();

builder.Services.AddAuthorizationBuilder()
    .AddPolicy(AuthPolicies.CaseRead, p => p.RequireClaim(AuthClaims.Scope, "case.read"))
    .AddPolicy(AuthPolicies.AdminOnly, p => p.RequireClaim(AuthClaims.Role, "admin"));
```

In this step `PolicyDemoController` had a stub `GET /cases` (policy `CaseRead`) next to `/admin/ping`. The stub was later replaced by the real [CasesController](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs) (see note 6), so [PolicyDemoController](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/PolicyDemoController.cs) now has only `/admin/ping`:

```csharp
[HttpGet("admin/ping")]
[Authorize(Policy = AuthPolicies.AdminOnly)]
public IActionResult AdminPing() => Ok(new { Message = "You are admin" });
```

---

## 4. Result

| User | `/whoami` | `/cases` | `/admin/ping` |
|---|---|---|---|
| `customer-akshay` (role `customer`) | 200 | 200 | **403** |
| `admin-staff` (role `admin`) | 200 | 200 | 200 |
| Not logged in or expired | 401 | 401 | 401 |

---

## 5. Question: "I never see this in Program.cs. What if I have 100 claims?"

The transformation is **one** registration. It maps claim shapes, not individual claims. 100 claims does not change it.

Standard practice:

1. **Keep `Program.cs` thin.** One line: `builder.Services.AddAuth(builder.Configuration);`. Details live in an extension method in the `Auth/` folder (same idea as `Registrations/` in `EC.Persistance`).
2. **Policies by size:**
   - Few roles (2 to 5): `[Authorize(Roles = "admin")]` or one or two policies. Fine for the POC.
   - Many permissions: custom `[HasPermission("case.read")]` attribute plus one `IAuthorizationHandler` plus a custom `IAuthorizationPolicyProvider` that builds the policy on demand. 100 permissions need zero registrations.
   - Middle ground: loop over a constants list and call `AddPolicy` for each.
3. **Do not put 100 claims in the token.** Tokens travel in an HTTP header and servers cap header size (about 8 KB). Put coarse data in the token (user id, roles, a few scopes). Resolve fine-grained permissions on the server (role to permissions mapping in the transformation, cached, or from a DB). Permission changes then need no new tokens.
4. **Share across services.** With many services, the `Auth/` code goes into a shared internal NuGet package. Each service calls `AddAuth()` and uses `[HasPermission(...)]`.

For the real ECommerce app (B2 step 6) we use the extension method plus `[HasPermission]`.
