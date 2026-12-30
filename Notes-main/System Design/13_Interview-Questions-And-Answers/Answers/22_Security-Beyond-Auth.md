# 22. Security Beyond Auth: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 22)
Notes: [Security Basics overview](../../05_Auth-And-Security/Security-Basics/00_Overview.md), [01 Broken Access Control](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md), [02 SQL Injection](../../05_Auth-And-Security/Security-Basics/02_SQL-Injection.md), [03 XSS](../../05_Auth-And-Security/Security-Basics/03_XSS.md), [04 CSRF and Cookies](../../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md), [05 CORS](../../05_Auth-And-Security/Security-Basics/05_CORS.md), [06 Secrets](../../05_Auth-And-Security/Security-Basics/06_Secrets.md), [07 TLS and Headers](../../05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md), [08 Rate limit, scanning, WAF](../../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and real code in this repo.

**Honest state of your repo (say this if asked, it is a strength to know your gaps):** the AuthPoc has real, working examples of resource-based ownership, a BFF with `HttpOnly` + `SameSite=Lax` cookie and a custom CSRF header, a CORS allow-list from config, and secrets via user-secrets. `EC.Api` itself has no CORS, no security headers and no rate limiter (the gateway has a per-IP rate limiter). Your own overview note lists this as a to-do. Do not claim the whole system is hardened. Say "the POC shows the pattern, here is what I would add to the service".

---

## 1. 🔥 You are reviewing a pull request for a new endpoint. Which security issues do you check?

**Say it:**
"I go in a fixed order so I do not miss things. First, who can call it: is there an auth attribute, and does the policy match the data? Second, object-level access: does the query itself filter by owner or tenant, or can user A pass user B's id? That is the most common real bug. Third, input: is every value parameterised, is the request bound to a DTO instead of the entity, are there size and range limits? Fourth, output: do we return more fields than the caller needs, and does an error leak a stack trace or SQL text? Fifth, secrets and config: nothing in appsettings, nothing logged, like tokens or card numbers. Sixth, abuse: is there rate limiting, pagination limits, and a timeout on downstream calls? Last, what is the new dependency, and is it patched. If it is a file upload or a cookie-based endpoint I add the specific checks for those. I keep it as a short checklist in the PR template so it is repeatable."

**Why it's true:**
- This is the OWASP Top 10 turned into review questions. Broken access control is the top item and `[Authorize]` alone does not cover it.
- The checklist is cheap in review and expensive after release. A missing ownership check is a one-line fix in review and a breach report later.
- Automated checks catch the rest: analyzers, `dotnet list package --vulnerable`, secret scanning in CI. Humans review the logic bugs that tools miss.
- Good reviewers ask "what could a logged-in attacker do?", not only "can an anonymous user get in?".

```csharp
// What I look for in the diff: a handler that trusts an id from the client.
// BAD
var c = await _db.Cases.FindAsync(id);

// GOOD: ownership is part of the query
var c = await _db.Cases.FirstOrDefaultAsync(x => x.Id == id && x.OwnerId == userId, ct);
```

**Trap:** *"The endpoint is internal only. Do you still review it this way?"* → "Yes. Internal callers get compromised, and one internal service with a bug becomes the way in. Zero trust means each service checks for itself."

**More:** [Security Basics overview](../../05_Auth-And-Security/Security-Basics/00_Overview.md) (the "To do: review EC.Api" list), [01_Broken-Access-Control.md](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md). Code: [CasesController.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs) shows scope plus ownership checks.

---

## 2. IDOR / broken access control: show a vulnerable endpoint and fix it

**Say it:**
"IDOR means the user is logged in, but the server never checks that the object is theirs. The endpoint takes an id, loads by id, and returns it. User A changes `/cases/5` to `/cases/6` and reads B's case. The fix is to put the ownership or tenant condition inside the query, so a row that is not yours simply does not exist for you. I then return 404, not 403, when the object is not visible, so the attacker cannot tell which ids exist. For multi-tenant systems I go one step further and use an EF Core global query filter, so a developer cannot forget the check. For rules that need the loaded object, like owner or admin, I use resource-based authorization with an `AuthorizationHandler`. GUIDs help against guessing but they are not the fix. The check is the fix."

**Why it's true:**
- `[Authorize]` proves authentication. It says nothing about whether this row belongs to this user.
- Filtering in the query avoids loading data the user must not see, so there is no leak through timing or a later bug.
- A global filter turns "remember to check" into "cannot forget". Watch out: `IgnoreQueryFilters()` and raw SQL bypass it.
- 404 vs 403 is a trade-off. 404 hides existence. 403 is clearer for legitimate users and for admins. In the AuthPoc controller I return 404 when the case is missing and 403 when it belongs to someone else, which does reveal that the id exists. That is acceptable for an internal app with GUID ids. In a public API I would return 404 for both.
- Also check list endpoints, search, exports and bulk operations. They are where the same bug hides.

```csharp
// Global filter: every query on Cases is scoped to the current tenant automatically
modelBuilder.Entity<Case>().HasQueryFilter(c => c.TenantId == _tenantProvider.TenantId);

// Resource-based authorization when the rule needs the loaded object
public sealed class CaseOwnerHandler : AuthorizationHandler<CaseOwnerRequirement, CaseItem>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext ctx, CaseOwnerRequirement req, CaseItem resource)
    {
        var userId = ctx.User.FindFirst("sub")?.Value;
        if (ctx.User.IsInRole("admin") || userId == resource.OwnerId) ctx.Succeed(req);
        return Task.CompletedTask;
    }
}
```

**Trap:** *"Where else does IDOR hide besides GET by id?"* → "Write endpoints that accept an `ownerId` in the body, nested routes like `/customers/5/cases/9` where only one id is checked, and bulk or export endpoints. The rule: never take identity or ownership from the client, take it from the token."

**More:** [01_Broken-Access-Control.md](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md), [Auth: 401 vs 403](../../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md), [Auth: Case write and ownership](../../05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md), [Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md). Code: [CaseOwnerHandler.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/CaseOwnerHandler.cs), [CasesController.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs) (owner is always taken from the token on create).

---

## 3. SQL injection still happens with EF Core. How?

**Say it:**
"LINQ queries are parameterised, so plain EF Core is safe. The problem is the escape hatches. If I build a string with interpolation and pass it to `FromSqlRaw` or `ExecuteSqlRaw`, the string is already built before EF sees it, so the attacker's text becomes SQL. The second place is dynamic sorting or column names, because parameters only work for values, not identifiers. A `sortBy` string put into raw SQL, or into a dynamic LINQ library, is injectable. Third, stored procedures that build dynamic SQL inside with string concatenation. The fix is `FromSqlInterpolated` or `FromSql` so values become parameters, an allow-list for column names, and a least-privilege database login so even a successful injection cannot drop tables."

**Why it's true:**
- `FromSqlInterpolated` and, in EF Core 7+, `FromSql` with an interpolated string turn each `{value}` into a `DbParameter`. `FromSqlRaw` with `$"..."` does not.
- Identifiers cannot be parameters in SQL Server. You must validate them against a fixed list.
- Parameterisation also helps plan caching, since the text of the query stays the same.
- A WAF is an extra layer and is not a fix. Attackers bypass pattern rules.
- Least privilege: app login has `db_datareader` / `db_datawriter` or specific grants, not `sa` or `db_owner`, and migrations run under a different identity.

```csharp
// BAD: string is built before EF sees it
var rows = await _db.Cases.FromSqlRaw($"SELECT * FROM Cases WHERE Title = '{title}'").ToListAsync(ct);

// GOOD: interpolation becomes a parameter
var rows = await _db.Cases.FromSqlInterpolated($"SELECT * FROM Cases WHERE Title = {title}").ToListAsync(ct);

// Dynamic sort: allow-list, never concatenate
var sortColumn = sortBy switch { "title" => "Title", "created" => "CreatedAt", _ => "CreatedAt" };
var sql = $"SELECT * FROM Cases ORDER BY {sortColumn}";   // safe: value comes from our own switch
var rows2 = await _db.Cases.FromSqlRaw(sql).ToListAsync(ct);
```

**Trap:** *"Is `EF.Functions.Like(x, userInput)` safe?"* → "It is not injectable, because it is a parameter. But the user can send `%` and `_` wildcards, so I escape them if the user should only get literal matching, and I limit input length."

**More:** [02_SQL-Injection.md](../../05_Auth-And-Security/Security-Basics/02_SQL-Injection.md). Code: the repo's data access is LINQ and projections only, see [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (no raw SQL anywhere, which is the easiest review to pass).

---

## 4. Stored vs reflected vs DOM XSS and the right defense for each

**Say it:**
"XSS means attacker script runs in another user's browser on my site. Stored XSS: the script is saved, like in a case comment, and runs for everyone who opens it. Reflected: the script is in the request, like a search term in the URL, and the server echoes it back. DOM-based: the server is not involved, my client JavaScript takes something from the URL or an API and writes it into the page with `innerHTML`. The core defense is the same for all three: never treat data as markup. Razor and Angular encode by default, so I avoid `Html.Raw`, `innerHTML` and `bypassSecurityTrust*`. If I must allow rich text, I sanitize with an allow-list library on the server. On top of that I add a Content Security Policy as a second wall, and `HttpOnly` cookies so a script cannot read the session. Context matters: encoding for HTML body is different from attribute, JavaScript, or URL."

**Why it's true:**
- Stored is the worst because the victim does nothing wrong. Reflected needs a victim to click a link. DOM XSS never appears in server logs.
- Output encoding must match the context. HTML encoding inside a `<script>` block does not protect you.
- CSP with no `unsafe-inline` and nonces or hashes blocks injected inline scripts. It is defense in depth, not the first line.
- SPA with a bearer token in `localStorage`: any XSS steals the token. That is one reason to prefer the BFF pattern with an `HttpOnly` cookie.
- `HttpOnly` stops reading the cookie but the script can still make requests as the user. So it reduces damage, it does not remove XSS.

```csharp
// Razor: encoded by default
<div>@comment.Text</div>

// DANGEROUS
<div>@Html.Raw(comment.Text)</div>

// CSP with a nonce (ASP.NET Core middleware)
app.Use(async (ctx, next) =>
{
    var nonce = Convert.ToBase64String(RandomNumberGenerator.GetBytes(16));
    ctx.Items["csp-nonce"] = nonce;
    ctx.Response.Headers["Content-Security-Policy"] =
        $"default-src 'self'; script-src 'self' 'nonce-{nonce}'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'";
    await next();
});
```

**Trap:** *"We use Angular, so XSS is solved?"* → "Mostly, for template binding. It breaks when someone uses `innerHTML` with a bypass, loads a vulnerable third-party script, or the backend returns HTML that the client renders raw."

**More:** [03_XSS.md](../../05_Auth-And-Security/Security-Basics/03_XSS.md), [07_TLS-And-Security-Headers.md](../../05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md). Code: the BFF keeps tokens off the browser, see [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs) (`HttpOnly`, `SaveTokens` server-side).

---

## 5. CSRF: when does it apply to a cookie-based API and not to a bearer-token API?

**Say it:**
"CSRF works because the browser attaches cookies automatically. If evil.com makes the user's browser send `POST bank.com/transfer`, the cookie goes along and the server thinks it is the user. With a bearer token, my JavaScript has to add the `Authorization` header by hand. A cross-site form or image cannot do that, so there is nothing to forge. So CSRF is a cookie problem, not a token problem. For cookie auth I use three layers: `SameSite=Lax` or `Strict` on the cookie, anti-forgery tokens or a required custom header on state-changing requests, and never changing state on GET. In my BFF POC, the cookie is `SameSite=Lax` and the BFF requires an `X-CSRF: 1` header on API calls. A forged cross-site request cannot set a custom header without a CORS preflight, and the BFF never approves that preflight."

**Why it's true:**
- `SameSite=Lax` blocks the cookie on cross-site POST, but still sends it on top-level GET navigation. So GET must be safe.
- `SameSite` is browser-enforced and treats same-site (same registrable domain) as same. A sibling subdomain you do not control is a gap, so I still add a token or header.
- A custom header forces a CORS preflight for cross-origin calls. That is why "must have a custom header" works as a CSRF defense when CORS is strict.
- Bearer-in-header is safe from CSRF but exposed to XSS token theft if stored in `localStorage`. Pick which risk you manage.
- If a bearer token is put in a cookie, you are back to CSRF.

```csharp
// Cookie settings (BFF)
options.Cookie.HttpOnly = true;
options.Cookie.SameSite = SameSiteMode.Lax;
options.Cookie.SecurePolicy = CookieSecurePolicy.Always;   // production

// Custom-header check, as in the POC
app.Use(async (ctx, next) =>
{
    if (ctx.Request.Path.StartsWithSegments("/bff/api") && ctx.Request.Headers["X-CSRF"] != "1")
    { ctx.Response.StatusCode = 403; return; }
    await next();
});
```

**Trap:** *"Is `SameSite=Lax` alone enough?"* → "For most cases yes, but I do not rely on one control. Old browsers, same-site subdomains and top-level GET side effects are the gaps, so I add a header or token."

**More:** [04_CSRF-And-Cookies.md](../../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md), [BFF: login, token forwarding, CSRF, refresh](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md). Code: [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs) (cookie flags and the `X-CSRF` middleware). Note the POC uses `SecurePolicy = SameAsRequest` because the sandbox is plain HTTP, and the code comment says use `Always` in production.

---

## 6. CORS: what does it protect and what does it not? Does it replace authentication?

**Say it:**
"CORS is a browser rule. It decides whether JavaScript from origin A may read a response from origin B. My API sets headers like `Access-Control-Allow-Origin`, and the browser enforces them. It protects the user: it stops a malicious site from reading my logged-in user's data from my API. It does not protect my API. `curl`, Postman and any server-side attacker ignore CORS completely. It also does not stop requests being sent. A simple cross-origin POST, like a form post, reaches the server and runs. Only the response is hidden. So CORS never replaces authentication or CSRF protection. In production I allow-list exact origins from config, never `AllowAnyOrigin`, and never combine wildcard with credentials."

**Why it's true:**
- Preflight (`OPTIONS`) happens for non-simple requests: methods like PUT or DELETE, custom headers like `Authorization`, or JSON content type. A bearer-token JSON API almost always triggers it.
- `Access-Control-Max-Age` caches the preflight result so you do not double your request count.
- Reflecting the request `Origin` back blindly is the same as allow-any and is a common real bug.
- CORS errors are often confused with server errors. In DevTools the request may show 200 on the server side while the browser blocks the read.
- Allow-list lives in config per environment, so dev can allow `localhost:4200` and prod cannot.

```csharp
builder.Services.AddCors(o => o.AddDefaultPolicy(p => p
    .WithOrigins(builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>() ?? [])
    .WithMethods("GET", "POST", "PUT", "DELETE")
    .WithHeaders("Authorization", "Content-Type")
    .SetPreflightMaxAge(TimeSpan.FromMinutes(10))));

app.UseCors();   // before UseAuthentication/UseAuthorization so preflight gets headers
```

**Trap:** *"So a request from curl with no Origin header: does CORS block it?"* → "No. CORS is not an access control on the server. If the endpoint has no auth, curl reads it."

**More:** [05_CORS.md](../../05_Auth-And-Security/Security-Basics/05_CORS.md), [Object Storage note, section 4 (CORS)](../../02_Database/16_Object-Storage.md). Code: [Demo.Api Program.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs) (allow-list read from `Cors:AllowedOrigins`, and a comment on why HTTPS redirection is off in the sandbox: the preflight cannot follow a redirect).

---

## 7. `SameSite`, `HttpOnly`, `Secure` cookie flags: what does each prevent?

**Say it:**
"`HttpOnly` means JavaScript cannot read the cookie, so an XSS script cannot steal the session cookie. `Secure` means the browser only sends it over HTTPS, so it cannot be sniffed on plain HTTP. `SameSite` controls whether the browser sends the cookie on cross-site requests. `Strict` never sends it cross-site. `Lax` sends it only on top-level navigations with a safe method like a link click. `None` sends it always but requires `Secure`. `Lax` is the usual choice and is the main CSRF defense. I also use the `__Host-` prefix for session cookies, which forces `Secure`, path `/` and no domain attribute, so a sibling subdomain cannot overwrite it."

**Why it's true:**
- Each flag stops a different attack: `HttpOnly` vs XSS theft, `Secure` vs network sniffing, `SameSite` vs CSRF.
- `Strict` can break UX: a link from email into your app arrives without the cookie, so the user looks logged out on the first click.
- OIDC login redirects back from the identity provider. With `form_post` response mode the callback is a cross-site POST, so correlation and nonce cookies need `SameSite=None; Secure`. The POC avoids this by using `ResponseMode = "query"` with `Lax`.
- Set a short lifetime and sliding expiry. Rotate the session on login to prevent session fixation.
- ASP.NET Core cookie auth defaults to `HttpOnly = true` and `SameSite = Lax`, but I set them explicitly so the intent is visible in review.

**Trap:** *"Why not `SameSite=None` so everything just works?"* → "Because that turns off the CSRF protection the browser gives for free. I use `None` only when a real cross-site flow needs it, and then I add a token."

**More:** [04_CSRF-And-Cookies.md](../../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md). Code: [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs) (session cookie, correlation cookie and nonce cookie flags, and the `ResponseMode = "query"` comment).

---

## 8. Where do secrets live from a dev laptop to production? What happens when one leaks?

**Say it:**
"On the laptop: .NET user-secrets, stored outside the repo, so nothing sensitive is in `appsettings.json`. In CI: pipeline secret variables or a vault integration, never printed in logs. In containers and Kubernetes: environment variables or mounted secrets, injected at runtime, not baked into the image. In production: a vault like Azure Key Vault or AWS Secrets Manager, read with a managed identity, so the app has no password to leak. .NET configuration layers these, so the code stays the same: `Configuration["Jwt:Key"]`. When one leaks, I treat it as compromised, not as maybe. I rotate it first, then find out where it was used and what it could access, check the logs for misuse, and remove it from git history if it was committed. Deleting the line is not enough, because git keeps history. Then I fix the cause: add secret scanning in CI and a pre-commit hook, so it does not happen again."

**Why it's true:**
- Order of response: revoke or rotate, then investigate, then clean up. Cleaning history before rotating leaves the secret live.
- Anyone who can pull a container image can read secrets baked into any layer, even if a later layer deletes the file.
- Kubernetes Secrets are base64, not encrypted. Enable encryption at rest and tight RBAC, or use a CSI driver to mount from the vault.
- Prefer identity over secrets. Managed identity to SQL or Key Vault means there is no password at all.
- Short-lived credentials limit blast radius. A leaked 1-hour token is a smaller incident than a leaked static key.
- Least privilege on the DB login. The app does not need `sa`.
- Signing keys, like the JWT key, need a rotation plan: publish the new key (JWKS) before using it, and keep the old one until old tokens expire.

```csharp
builder.Configuration.AddAzureKeyVault(new Uri(vaultUri), new DefaultAzureCredential());

builder.Services.AddOptions<PaymentOptions>()
    .BindConfiguration("Payment")
    .ValidateDataAnnotations()
    .ValidateOnStart();   // fail fast if a secret is missing
```

**Trap:** *"The secret was in a private repo for two minutes. Do you still rotate?"* → "Yes. Clones, forks, CI caches and secret-scanning bots mean two minutes is enough. Rotation is cheap compared with the doubt."

**More:** [06_Secrets.md](../../05_Auth-And-Security/Security-Basics/06_Secrets.md), [Docker answers, Q6 config and secrets](01_Docker-Containers.md). Code: [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs) (`ClientSecret` comment says user-secrets, never appsettings), [ServiceTokenProvider.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs) (client credentials secret comes from options).

---

## 9. Which security headers do you set and what does each do?

**Say it:**
"I set a small set globally in middleware or at the gateway. `Strict-Transport-Security` tells the browser to use HTTPS only for my domain. `Content-Security-Policy` limits where scripts and resources can load from, which is the second wall against XSS. `X-Content-Type-Options: nosniff` stops the browser from guessing a file type, so an uploaded text file is not run as a script. `frame-ancestors` in CSP, or `X-Frame-Options: DENY`, stops other sites from putting my page in an iframe, which is clickjacking. `Referrer-Policy` limits how much of my URL goes to other sites. `Permissions-Policy` turns off browser features I do not use, like camera. For APIs that return JSON I also set `Cache-Control: no-store` on sensitive responses and remove the `Server` header. I check the result with a scanner and DevTools."

**Why it's true:**
- HSTS has a `max-age`, usually one year, and `includeSubDomains`. `preload` is hard to undo, so I only add it when every subdomain is HTTPS. In ASP.NET Core `UseHsts()` is skipped on localhost and defaults to 30 days, so I set it explicitly.
- CSP rolls out in report-only mode first (`Content-Security-Policy-Report-Only`) so I see violations before I break pages.
- Headers set in the app can be dropped by a proxy and headers set at the proxy can be missed by direct calls. Pick one owner, usually the gateway or reverse proxy, and test end to end.
- For a pure JSON API, CSP and frame headers matter less than `nosniff` and `no-store`. For the SPA host page they matter a lot.
- TLS terminates at the load balancer or YARP in many setups. Internal traffic may then be plain HTTP. "TLS everywhere" means encrypting inside too.

```csharp
app.UseHsts();
app.UseHttpsRedirection();
app.Use(async (ctx, next) =>
{
    var h = ctx.Response.Headers;
    h["X-Content-Type-Options"] = "nosniff";
    h["Referrer-Policy"] = "strict-origin-when-cross-origin";
    h["Permissions-Policy"] = "camera=(), microphone=(), geolocation=()";
    h["Content-Security-Policy"] = "default-src 'self'; frame-ancestors 'none'; object-src 'none'";
    await next();
});
```

**Trap:** *"Does HSTS protect the very first visit?"* → "No. The first request can still be plain HTTP. HSTS preload lists fix that, and the redirect should go to HTTPS at once."

**More:** [07_TLS-And-Security-Headers.md](../../05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md). Code: [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs) has `UseHttpsRedirection` but no header middleware yet, which is a known gap in your own overview note's to-do list. This is a good thing to say: "I know exactly what is missing."

---

## 10. 🧠 A dependency has a critical CVE. What is your process?

**Say it:**
"First, triage, not panic. Is the vulnerable code path actually reachable in how we use the package? Is it a direct or a transitive dependency? What is the score and is there a known exploit in the wild? I check the whole estate with `dotnet list package --vulnerable --include-transitive` and our software bill of materials to see every service that uses it. If it is reachable and exploitable, I treat it as an incident: patch or upgrade, or pin a fixed transitive version, run the tests, and ship the fix through the normal fast lane. If no fix exists, I mitigate: disable the feature, add a WAF rule, or restrict network access. I set a time target by severity, like critical in 48 hours. Afterwards I check that CI would have caught it: Dependabot or Snyk pull requests, a scan step that fails the build, and a rebuild schedule for base images."

**Why it's true:**
- Most vulnerabilities are in transitive packages. Central package management and lock files (`packages.lock.json`) make the full tree visible and repeatable.
- "Reachable" matters. A CVE in a parser you never call is lower urgency than one on your public endpoint. But document that reasoning.
- Container base images carry OS-level CVEs too. Rebuild images regularly, not only when code changes.
- NuGetAudit in the SDK (on by default in recent .NET SDKs, verify the version you use) warns at restore time.
- Speed depends on tests. A service with good integration tests can patch a dependency in hours. Without tests every patch is a risk, so people delay.
- Communicate: tell security and the service owners, track it in a ticket, and record the decision.

```bash
dotnet list package --vulnerable --include-transitive
dotnet list package --outdated
```

```xml
<!-- Directory.Build.props: fail the build on known vulnerable packages -->
<PropertyGroup>
  <NuGetAudit>true</NuGetAudit>
  <NuGetAuditMode>all</NuGetAuditMode>
  <WarningsAsErrors>$(WarningsAsErrors);NU1903;NU1904</WarningsAsErrors>
</PropertyGroup>
```

**Trap:** *"The fix is a major version bump with breaking changes. Do you wait?"* → "Not for a critical, reachable CVE. I first apply a short-term mitigation, then schedule the upgrade with a deadline. Waiting without a mitigation is the risky option."

**More:** [08_RateLimiting-DependencyScanning-WAF.md](../../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md). Code: [EC.Api.csproj](../../../../CoreApplication/EC.Api/EC.Api/EC.Api.csproj) shows the real package list a scan would run over, including preview packages such as `Serilog.AspNetCore 10.0.1-dev` that I would flag in a production review.

---

## 11. What is mass assignment (over-posting) and how do you prevent it in ASP.NET Core?

**Say it:**
"Mass assignment is when the framework binds the request body straight onto my entity, so the client can set fields they should never control, like `IsAdmin`, `OwnerId` or `Price`. The classic example is posting `{ "title": "x", "isAdmin": true }` to an endpoint that takes a `User` entity. The fix is simple: never bind to entities. I bind to a request DTO that contains only the fields the caller may set, and I map them explicitly. Identity fields like owner or tenant come from the token, not the body. In the domain, I use private setters and methods like `Close()` so state changes go through rules. For JSON I use `required` and `[JsonIgnore]` where needed, and for PATCH I only apply an allow-list of paths."

**Why it's true:**
- It is part of OWASP's "broken object property level authorization".
- It also works in reverse: returning entities leaks fields. Use response DTOs or projections like `Select(...)`.
- Auto-mappers can silently map extra fields. Review the mapping profile, or map by hand for write models.
- With records, the DTO is short and immutable: `record CreateCaseRequest(string Title)`.
- Validation belongs on the DTO too: length limits, ranges, `[StringLength]`, FluentValidation.

```csharp
// BAD: client can set OwnerId, IsClosed, anything on Case
[HttpPost] public async Task<IActionResult> Create(Case entity) { ... }

// GOOD
public sealed record CreateCaseRequest([property: StringLength(200)] string Title);

[HttpPost]
public IActionResult Create(CreateCaseRequest request)
{
    var userId = User.FindFirst("sub")?.Value;         // owner is the caller, never from the body
    var item = store.Add(userId!, request.Title);
    return CreatedAtAction(nameof(Get), new { id = item.Id }, item);
}
```

**Trap:** *"We have a DTO but AutoMapper maps it onto the entity. Safe?"* → "Only if the DTO has no sensitive property. The DTO is the allow-list, so I review it like a contract."

**More:** [01_Broken-Access-Control.md](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md). Code: [CasesController.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs) (owner never taken from the request body), [CaseController.cs](../../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs) (binds `CreateCaseDto`, not the `Case` entity, then builds the command by hand), [Case.cs](../../../../CoreApplication/EC.Domain/Case.cs) (internal constructor and factory; note some properties still have public setters, which I would tighten).

---

## 12. How do you store passwords and what is wrong with fast hashes?

**Say it:**
"I do not store passwords at all if I can avoid it. I use an identity provider, like Keycloak or Entra ID, so the app never sees a password. If I must store them, I use a slow, salted, purpose-built hash: Argon2id, or bcrypt, scrypt, or PBKDF2 with a high iteration count. Fast hashes like MD5, SHA-1 or plain SHA-256 are the problem, because they are built to be fast, and an attacker with a GPU can try billions of guesses per second against a stolen database. A slow hash makes each guess expensive. A unique random salt per user stops rainbow tables and stops two users with the same password from having the same hash. In ASP.NET Core, `PasswordHasher` from Identity does PBKDF2 with a salt and stores the parameters in the hash, so I can raise the cost later and rehash on login."

**Why it's true:**
- Encryption is not hashing. Passwords must be one-way. Reversible encryption means a key leak exposes every password.
- Salt is not secret. Its job is uniqueness. A pepper (a secret kept outside the DB, for example in the vault) adds extra protection if only the DB leaks.
- The cost factor is tuned so one hash takes about 100 to 500 ms on your hardware. Check the current OWASP password storage cheat sheet for recommended parameters. Iteration counts keep rising, so verify the number you pick.
- Compare hashes with a constant-time comparison to avoid timing leaks. The Identity hasher does this.
- Slow hashes are CPU heavy, so login endpoints need rate limiting and lockout, otherwise they become a denial-of-service target.
- Beyond hashing: breached-password check, MFA, and uniform error messages ("invalid credentials") to avoid user enumeration.

```csharp
var hasher = new PasswordHasher<User>();
var hash = hasher.HashPassword(user, password);            // salt + params embedded
var result = hasher.VerifyHashedPassword(user, hash, input);
if (result == PasswordVerificationResult.SuccessRehashNeeded)
{
    user.PasswordHash = hasher.HashPassword(user, input);  // upgrade cost on next login
}
```

**Trap:** *"Why not SHA-256 with a salt?"* → "The salt stops precomputed tables, but SHA-256 is still fast, so each guess is cheap. The slowness is the defense, not the salt."

**More:** [Auth overview: why AuthN and AuthZ](../../05_Auth-And-Security/Auth/1_Why-AuthN-AuthZ.md), [Keycloak setup](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md). In this repo the passwords are delegated to Keycloak, see [AuthPoc/README.md](../../../../AuthPoc/README.md). Say that honestly: "I delegated credentials to the identity provider, which is the senior answer."

---

## 13. What do you put in a threat model for a new feature?

**Say it:**
"I keep it light and do it at design time, in about an hour with the team. I draw the data flow: who calls what, where data is stored, and where the trust boundaries are, like internet to gateway, service to service, and service to third party. Then I walk each boundary with STRIDE: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. For each threat I write the mitigation and who owns it, or I accept the risk on record. I focus on what the new feature adds: a file upload adds malware and storage permissions, a webhook adds forged callbacks and replay, a search endpoint adds data leaks across tenants. The output is a short list of security requirements that go into the tickets and the test plan, not a long document nobody reads."

**Why it's true:**
- Cheap to fix at design time, expensive after release.
- Concrete outputs: abuse cases as tests ("user A cannot read user B's file"), rate limit numbers, audit log events, which secrets and which roles are needed.
- Prioritise by impact times likelihood. Do not try to fix everything.
- Review again when the design changes, not once a year.
- Common findings: missing ownership checks, over-broad service tokens, unauthenticated internal endpoints, no limits on payload size, secrets in logs, and no audit trail for admin actions.

Short template I can recite:

| Step | Output |
| --- | --- |
| Assets | What is worth stealing or breaking: PII, money, tokens |
| Data flow | Diagram with trust boundaries |
| Threats | STRIDE per boundary |
| Mitigations | Control, owner, test |
| Residual risk | Accepted by whom, until when |

**Trap:** *"Threat modelling slows delivery. How do you keep it light?"* → "Time-box it, do it only for features that change the attack surface, and turn the results into tickets and tests, so it pays for itself."

**More:** [Security Basics overview](../../05_Auth-And-Security/Security-Basics/00_Overview.md) (defence in depth), [Auth: API to API](../../05_Auth-And-Security/Auth/3-Api-To-Api/1_Overview-And-Setup.md) (a worked example of service identity), [HTTP-Resilience: rate limiter and load shedding](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md) (the DoS mitigations). Code: [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) (per-IP fixed window limiter with `Retry-After`; note it says no auth at the gateway yet).

---

### Quick recall
PR review: authz, object-level access, input, output, secrets, abuse limits, dependencies. IDOR: ownership in the query, 404, global filter, never take ids of owner from the body. EF injection: `FromSqlRaw` with interpolation, dynamic identifiers. XSS: encode output, CSP, HttpOnly, BFF. CSRF is a cookie problem: SameSite plus token or custom header. CORS is a browser rule for the user, not API security. Flags: HttpOnly vs XSS, Secure vs sniffing, SameSite vs CSRF. Secrets: user-secrets, vault, managed identity, rotate first on leak. Headers: HSTS, CSP, nosniff, frame-ancestors, Referrer-Policy. CVE: triage reachability, patch, mitigate, fix the pipeline. Mass assignment: bind DTOs. Passwords: delegate, else Argon2id or bcrypt or PBKDF2, slow plus salt. Threat model: data flow, STRIDE, tickets.

Next: Topic 23, REST vs gRPC vs GraphQL, API design.
