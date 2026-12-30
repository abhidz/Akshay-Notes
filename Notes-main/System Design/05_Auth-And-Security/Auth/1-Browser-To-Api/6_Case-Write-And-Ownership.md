# 6. Case Write and Ownership (resource-based authorization)

Back to [1_Overview-And-Flow.md](1_Overview-And-Flow.md). Builds on [4_Authorization-401-vs-403.md](4_Authorization-401-vs-403.md).

Code: [Controllers/CasesController.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs), [Auth/CaseOwnerHandler.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/CaseOwnerHandler.cs), [Cases/CaseStore.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Cases/CaseStore.cs), [Cases/CaseItem.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Cases/CaseItem.cs), [Auth/AuthClaims.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/AuthClaims.cs), [Program.cs#L31-L39](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L31-L39).

All auth learning stays inside `AuthPoc/`. The real `EC.Api` is not touched. This step brings the real-app pieces (write scope, per-user data) into the POC.

---

## 1. What and why

Scope and role policies ([note 4](4_Authorization-401-vs-403.md)) answer "may this kind of caller do this kind of thing?". They cannot answer "may this caller touch **this** case?". That needs the case itself, so it is a **resource-based** rule.

| Question | Tool | Example |
|---|---|---|
| May this app do reads or writes at all? | Scope policy | `case.read`, `case.write` |
| What kind of user is it? | Role policy | `admin` |
| Does this exact record belong to the caller? | Resource-based handler | owner of the case, or admin |

Why a normal policy is not enough: a policy only sees the user's claims. The owner is stored on the loaded case, so the check needs both.

---

## 2. The data: in-memory cases with an owner

[CaseItem.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Cases/CaseItem.cs) holds `Id`, `OwnerId`, `Title`, `CreatedAt`. [CaseStore.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Cases/CaseStore.cs#L8) is a `ConcurrentDictionary` registered as a singleton. No database, so the POC has real per-user data to protect.

`OwnerId` is the token's `sub`, which the claims transformation exposes as the `ec_user_id` claim.

---

## 3. New policies

[AuthClaims.cs#L13-L14](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/AuthClaims.cs#L13): `CaseWrite` and `CaseOwner` added next to `CaseRead` and `AdminOnly`.

Registration, [Program.cs#L31-L39](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs#L31-L39):

```csharp
builder.Services.AddSingleton<IAuthorizationHandler, CaseOwnerHandler>();
builder.Services.AddSingleton<CaseStore>();

builder.Services.AddAuthorizationBuilder()
    .AddPolicy(AuthPolicies.CaseRead, p => p.RequireClaim(AuthClaims.Scope, "case.read"))
    .AddPolicy(AuthPolicies.CaseWrite, p => p.RequireClaim(AuthClaims.Scope, "case.write"))
    .AddPolicy(AuthPolicies.CaseOwner, p => p.AddRequirements(new CaseOwnerRequirement()))
    .AddPolicy(AuthPolicies.AdminOnly, p => p.RequireClaim(AuthClaims.Role, "admin"));
```

`case.write` was already requested by Angular (`scope: openid case.read case.write`) but nothing enforced it until now.

---

## 4. The ownership rule: [CaseOwnerHandler.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/CaseOwnerHandler.cs)

```csharp
public sealed class CaseOwnerHandler : AuthorizationHandler<CaseOwnerRequirement, Cases.CaseItem>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, CaseOwnerRequirement requirement, Cases.CaseItem resource)
    {
        var userId = context.User.FindFirst(AuthClaims.UserId)?.Value;
        var isAdmin = context.User.HasClaim(AuthClaims.Role, "admin");

        if (isAdmin || (userId is not null && userId == resource.OwnerId))
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}
```

The handler is typed with the resource (`CaseItem`), so ASP.NET Core passes the loaded case in. Rule: the owner or an admin may access it.

---

## 5. The endpoints: [CasesController.cs](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs)

| Endpoint | Line | Rule | Why |
|---|---|---|---|
| `GET /cases` | [L14-L15](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs#L14) | `case.read`; admin sees all, others only their own | A list must not leak other users' data |
| `GET /cases/{id}` | [L29-L39](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs#L29) | `case.read` + ownership: 404 if missing, 403 if not the owner | Scope alone would let any user read any id |
| `POST /cases` | [L44-L53](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs#L44) | `case.write` | Writes need the write scope |

The ownership check is one call, [L38](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs#L38):

```csharp
var result = await authorization.AuthorizeAsync(User, item, AuthPolicies.CaseOwner);
return result.Succeeded ? Ok(item) : Forbid();
```

The owner on create is the caller's `sub`, never a field from the request body, so a client cannot create a case in someone else's name ([L53](../../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs#L53)).

The old stub `GET /cases` in `PolicyDemoController` was removed because it conflicted with the new route. That controller now holds only `/admin/ping`.

---

## 6. Angular test buttons

[app.component.html](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.html) has a title box with **POST /cases**, and an id box with **GET /cases/{id}**. After a create, the new case id is filled into the id box. Code in [app.component.ts](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts) (`createCase`, `lastCaseId`).

---

## 7. Test setup and results

Extra Keycloak user: `customer-bob` (role `customer`, password `Pass@123`), needed to test someone else's case. Test order: akshay creates a case, bob tries to read it, admin reads it.

| Caller | Call | Result |
|---|---|---|
| `customer-akshay` | `POST /cases` | 201, owner is akshay |
| `customer-akshay` | `GET /cases/{id}` | 200 |
| `customer-bob` | `GET /cases/{id}` (akshay's case) | **403** |
| `customer-bob` | `GET /cases` | `[]` (own cases only) |
| `admin-staff` | `GET /cases/{id}` and `GET /cases` | 200, sees all |
| Token without `case.write` | `POST /cases` | 403 |

The Worker from [3-Api-To-Api](../3-Api-To-Api/1_Overview-And-Setup.md) still gets 200 on `/cases`, with an empty list for its service account.

---

## 8. Problems we hit

| Problem | Cause | Fix |
|---|---|---|
| `POST /cases` returned **405 Method Not Allowed**, response header `Allow: GET` | Demo.Api was still running the old build, where `/cases` was only a GET stub | Stop (Ctrl+C) and `dotnet run --launch-profile http` again. A running `dotnet run` does not pick up code changes |
| Keycloak showed "Update Account Information" for `customer-bob` | The new user had no email, first name or last name, and Keycloak's Verify Profile step requires them at first login | Fill in the form once, or set email, first name, last name and Email verified on the user in the admin console |
