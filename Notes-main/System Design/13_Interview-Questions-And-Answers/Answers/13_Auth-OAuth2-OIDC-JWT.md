# 13. Authentication and Authorization (OAuth2, OIDC, JWT): Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 13)
Notes: [Auth roadmap](../../05_Auth-And-Security/Auth/0_Auth-RoadMap.md), [2 OAuth2 vs OIDC vs JWT](../../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md), [3 Grant types](../../05_Auth-And-Security/Auth/3_OAuth2-Grant-Types.md), [4 Code + PKCE](../../05_Auth-And-Security/Auth/4_OAuth2-AuthCode-PKCE.md), [5 BFF](../../05_Auth-And-Security/Auth/5_OAuth2-BFF-AuthCode-With-Secret.md), [6 Client credentials](../../05_Auth-And-Security/Auth/6_OAuth2-Client-Credentials.md), [7 Refresh token](../../05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md), [8 Implementation plan](../../05_Auth-And-Security/Auth/8_Implementation-Plan.md), [9 Keycloak setup](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md)

**What the repo really demonstrates (verified in code):** the `AuthPoc` sandbox with Keycloak. Folder 1 has an API with `AddJwtBearer`, scope and role policies, a claims transformation, and a resource-based ownership handler ([Program.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs), [CaseOwnerHandler.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/CaseOwnerHandler.cs)). Folder 2 has a BFF with OIDC cookie login, server-side refresh, a CSRF header check, and YARP forwarding the bearer token ([Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs)). Folder 3 has a worker using client credentials with a token cache ([ServiceTokenProvider.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs)). **Not built or not yet tested:** refresh token rotation and reuse detection test (note 5 section 4 says "test, not yet run"), key rotation, token revocation or deny list, multi-tenant claims in the POC, token exchange. Those answers are "how I would do it".

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

---

## 1. 🔥 Explain OAuth2 vs OIDC vs JWT to a developer who mixes them up.

**Say it:**
"They answer different questions and sit at different levels. OAuth2 is a framework for delegated authorization: how an app gets permission to call an API on behalf of a user, without the user giving the app their password. The result is an access token. OIDC, OpenID Connect, is a thin layer on top of OAuth2 that adds authentication: it defines the ID token and the userinfo endpoint, so the app learns who logged in. JWT is only a token format, a signed JSON with header, payload and signature. Access tokens are often JWTs, ID tokens always are, but OAuth2 does not require JWT. A simple way to remember it: OAuth2 is the keycard system, OIDC is the ID badge that says who you are, and JWT is the plastic the card is made of. Practical rule: the app uses the ID token to know the user, and the API uses the access token to decide what is allowed. The API should never accept an ID token."

**Why it's true:**
- OAuth2 came first (2012) and was misused as a login system. OIDC (2014) fixed that by adding the ID token, with claims like `sub`, `iss`, `aud`, `nonce`.
- Access token audience is the API. ID token audience is the client app. Mixing them up is a real security bug.
- JWT is signed (JWS), not encrypted. Anyone can read the payload, so no secrets in it.
- An access token can also be opaque, a random string that the API checks by calling the IdP's introspection endpoint. That is the alternative to JWT.
- Authentication vs authorization at runtime: login happens first, then authorization. In standards, OAuth2 is the base and OIDC is added on top. Both are true.

```csharp
// API side: it only cares about the access token (a JWT here), validated against the issuer's keys
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o => { o.Authority = cfg["Auth:Authority"]; o.Audience = cfg["Auth:Audience"]; });
```

**More:** note [2 OAuth2 vs OIDC vs JWT, section 1 family tree and "two different orders"](../../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md). Code: [Demo.Api Program.cs (AddJwtBearer)](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs). Notes on the code: [2_Demo-Api-JWT-Validation.md](../../05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md).

**Trap:** *"Can I use the ID token to call my API?"* → "No. It is meant for the client to learn the user's identity. The API should require an access token with the right audience and scopes."

---

## 2. 🔥 Why Authorization Code with PKCE for a SPA, and why not the implicit flow?

**Say it:**
"A SPA is a public client. It cannot keep a secret, because its code is downloaded by the browser. The implicit flow returned the access token directly in the redirect URL fragment. URLs leak: browser history, logs, referrer headers, extensions. So anyone who sees the URL gets a usable bearer token, and there is no way to bind the token to the app that asked. It is deprecated in the OAuth security best practice. Authorization Code with PKCE splits it in two. The redirect carries only a short-lived one-time code, plus a hash of a random secret, the code challenge. Then the app makes a back-channel POST with the code and the original secret, the code verifier. The server hashes it, compares with the challenge, and only then returns tokens in the response body. Someone who steals the code from the URL cannot use it without the verifier. PKCE does not protect against XSS, since script in the page can read tokens in memory. That is the reason many teams use a BFF."

**Why it's true:**
- PKCE: `code_challenge = BASE64URL(SHA256(code_verifier))`, method `S256`. Use S256, not `plain`.
- The code is single-use and expires in about a minute. The token endpoint also checks the redirect URI and client ID.
- Also use `state` for CSRF on the redirect and `nonce` to bind the ID token to the session. OAuth 2.1 makes PKCE required for all authorization code clients.
- Redirect URIs must be exact-match registered. Wildcards are an attack surface.
- In the repo: the `web-client` is public with PKCE `S256` in Keycloak, and the Angular app uses a library for the flow.

```json
// token request body, sent by the SPA over TLS (back channel)
grant_type=authorization_code
code=CODE-1
redirect_uri=https://app/callback
client_id=web-client
code_verifier=<the original random secret>
```

**More:** notes [4 Code + PKCE, section 4 (why two calls, why Implicit was dropped, what an attacker gets)](../../05_Auth-And-Security/Auth/4_OAuth2-AuthCode-PKCE.md), [3 Grant types (dead grants)](../../05_Auth-And-Security/Auth/3_OAuth2-Grant-Types.md), [Angular login note](../../05_Auth-And-Security/Auth/1-Browser-To-Api/3_Angular-Login-PKCE.md), [Keycloak setup: `web-client` settings](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md).

**Trap:** *"If PKCE is used, is it safe to keep tokens in localStorage?"* → "No. PKCE protects the code exchange, not storage. XSS can read localStorage. Keep tokens in memory, or better use a BFF so the browser never has them."

---

## 3. What is the BFF pattern and why do many teams keep tokens out of the browser?

**Say it:**
"BFF, backend for frontend, is a small server that sits between the browser and the APIs and acts as the OAuth client. The user logs in with Authorization Code against the IdP, but it is the BFF that receives and stores the tokens. The browser only gets an HttpOnly, Secure, SameSite session cookie. When the SPA calls `/bff/api/...`, the BFF swaps the cookie for the access token and forwards the call to the API. It also refreshes tokens server-side. The reason is XSS. If a token lives in browser JavaScript, any injected script can steal it and use it from anywhere until it expires. With a cookie marked HttpOnly, script cannot read it. The cost: one more component to run, server-side session state when scaled out, and CSRF becomes the main risk, which I handle with SameSite and a required custom header."

**Why it's true:**
- The BFF is a confidential client, so it can hold a `client_secret` and still use PKCE on top.
- Browser to BFF is not OAuth. It is plain cookie session. The BFF to API leg uses bearer tokens.
- XSS can still make requests as the user while the page is open, through the BFF, but it cannot steal a long-lived token and replay it elsewhere. That limits the damage.
- Honest detail about my POC: `SaveTokens = true` keeps the tokens inside the encrypted auth cookie ticket, so the tokens do travel in the cookie, encrypted by Data Protection. For production I would use a server-side ticket store (`ITicketStore` with Redis) so the cookie only holds a session ID, and share Data Protection keys across instances.
- Open redirect protection on `returnUrl` is included in the POC (`SafeReturnUrl`).
- Mobile apps normally use Code + PKCE directly, a BFF is mainly for browser SPAs.

```csharp
// Demo.Bff: cookie session in front, OIDC code flow behind, bearer attached when proxying
.AddCookie(o => { o.Cookie.HttpOnly = true; o.Cookie.SameSite = SameSiteMode.Lax;
                  o.Events.OnValidatePrincipal = TokenRefresher.RefreshIfNeeded; })
.AddOpenIdConnect(o => { o.ResponseType = "code"; o.UsePkce = true; o.SaveTokens = true; /* ... */ });

// YARP transform: cookie in, bearer out
var accessToken = await ctx.HttpContext.GetTokenAsync("access_token");
ctx.ProxyRequest.Headers.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
```

**More:** notes [5 BFF, sections 1 and 2](../../05_Auth-And-Security/Auth/5_OAuth2-BFF-AuthCode-With-Secret.md), [BFF login, forwarding, CSRF, refresh](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md), [CSRF and cookies](../../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md). Code: [Demo.Bff Program.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Program.cs), [TokenRefresher.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/TokenRefresher.cs), [AuthController.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Controllers/AuthController.cs).

**Trap:** *"Does a BFF remove the XSS problem?"* → "No, it reduces it. Script can still call the API as the user while the page is open, but it cannot exfiltrate a token to use later. I still need CSP and output encoding."

---

## 4. A JWT is stolen. How do you revoke it, given the API validates it without calling the IdP?

**Say it:**
"A self-contained JWT cannot be revoked by itself, because the API only checks signature and expiry. So the design is to limit the damage window and add revocation only where it matters. First, short access token lifetime, 5 to 15 minutes, so a stolen token dies fast. Second, revoke at the source: disable the user or revoke the refresh token and session at the IdP, so no new access tokens are issued. Third, for high-risk cases I add a check in the API: a small deny list in Redis keyed by token ID `jti` or session ID `sid`, or a per-user 'tokens issued before X are invalid' timestamp, checked in the token-validated event. It costs one cache lookup per request. For very sensitive operations, I can use opaque tokens with introspection, which gives instant revocation at the cost of a call to the IdP, or require step-up authentication. In the worst case, a compromised signing key means rotating keys."

**Why it's true:**
- The trade-off is stateless validation (fast, scalable) vs instant revocation (needs state). Pick per risk.
- The deny list stays small, because entries only need to live until the token's natural expiry.
- Refresh token revocation is the main lever: a stolen refresh token is far more dangerous than an access token, since it mints new ones for days. See question 12.
- Sender-constrained tokens (DPoP or mTLS-bound) make a stolen token useless without the private key. Mention as the modern answer, verify support in your IdP.
- Keycloak: logout and admin actions end the session, and its "not-before" policy can invalidate older tokens at clients that check it. Verify behaviour for your version.
- The POC note says it plainly: refresh is not a revocation tool. Disabling a user stops refresh, but the current access token lives until expiry. That is why they are short.

```csharp
.AddJwtBearer(o =>
{
    o.Events = new JwtBearerEvents
    {
        OnTokenValidated = async ctx =>
        {
            var cache = ctx.HttpContext.RequestServices.GetRequiredService<IDistributedCache>();
            var jti = ctx.Principal!.FindFirst("jti")?.Value;
            var sub = ctx.Principal.FindFirst("sub")?.Value;
            var iat = long.Parse(ctx.Principal.FindFirst("iat")!.Value);

            if (jti is not null && await cache.GetStringAsync($"revoked:jti:{jti}") is not null)
                ctx.Fail("Token revoked");
            var validAfter = await cache.GetStringAsync($"valid-after:{sub}");   // set on password change, "log out everywhere"
            if (validAfter is not null && iat < long.Parse(validAfter))
                ctx.Fail("Token issued before revocation point");
        }
    };
});
```

**More:** notes [7 Refresh token, section 4 "what refresh does not do"](../../05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md), [1 Why AuthN/AuthZ (tokens vs sessions)](../../05_Auth-And-Security/Auth/1_Why-AuthN-AuthZ.md), [Redis basics](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md). The deny-list code is illustrative, not in the POC.

**Trap:** *"So JWTs are bad because you cannot revoke them?"* → "They trade instant revocation for scalability. With short lifetimes, refresh revocation, and a deny list for the sensitive paths, the trade is usually good."

---

## 5. Access token lifetime and refresh token handling: what are your choices and trade-offs?

**Say it:**
"Access tokens are short, 5 to 15 minutes, because they cannot be easily revoked and they travel with every request. Refresh tokens are longer, minutes to days, and are stored more carefully because they can mint new access tokens. My choices: where to keep the refresh token, and how to protect it. Best is server-side in a BFF, so the browser never sees it. For a public SPA, use refresh token rotation: every refresh returns a new refresh token and the old one dies, plus reuse detection, so a stolen one is caught. Also cap it with an idle timeout and an absolute session maximum. Shorter access token means more refresh traffic and smaller exposure window. Longer means fewer IdP calls but a bigger window. I pick around 5 to 15 minutes, and sliding refresh with an absolute cap like 8 to 10 hours for a workday session. For machines there is no refresh token: the client just asks again with client credentials."

**Why it's true:**
- In my Keycloak sandbox: access token 5 minutes, refresh via `grant_type=refresh_token`, the SSO session idle default of 30 minutes and SSO max 10 hours (from my notes, defaults of Keycloak).
- Silent renew: the SPA library renews about 30 seconds before expiry. In the BFF, `TokenRefresher` does the same in the cookie validation event.
- Concurrency: with rotation on, two tabs refreshing at once can look like reuse. Fix with a small reuse leeway, or a single refresher (BFF, or one tab, or a lock).
- Mobile apps store refresh tokens in the platform secure store (Keychain, Keystore). Browsers: avoid `localStorage`.
- Scopes: request only what you need. Refresh can return fewer scopes, not more.
- Failure mode to plan for: refresh fails (revoked or expired session). The client must clear state and send the user to login, and not retry in a loop.

| Choice | Pro | Con |
|---|---|---|
| Short AT (5 min) | Small theft window | More refreshes |
| Long AT (1 h) | Fewer IdP calls | Cannot revoke for an hour |
| RT in BFF | Never in browser | Server session state |
| RT in browser with rotation | No server state | XSS can steal it |

**More:** notes [7 Refresh token (rotation, what refresh does not do)](../../05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md), [Token expiry and refresh (Angular config, the 401 we reproduced)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md), [BFF server-side refresh](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md). Code: [TokenRefresher.cs](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/TokenRefresher.cs).

**Trap:** *"Why not make access tokens 24 hours and skip refresh?"* → "Then a stolen token works for a day and I cannot cut it off. Short access plus refresh lets the IdP re-check the user's status every few minutes."

---

## 6. What exactly does your API validate in a JWT (issuer, audience, signature, expiry, clock skew)?

**Say it:**
"Five things on every request. The signature, using the issuer's public key from the JWKS, picked by the `kid` in the header, and I restrict allowed algorithms so `none` or a downgrade is rejected. The issuer, `iss`, must equal my trusted IdP. The audience, `aud`, must contain my API, so a token meant for another service is refused. The lifetime, `exp` and `nbf`. And the clock skew: the default tolerance in .NET is 5 minutes, which I usually shorten to 30 to 60 seconds, since that is added on top of expiry. After authentication, I check authorization separately: scopes, roles, and ownership. I never trust claims before the signature has been verified, and I never accept tokens signed with a key I did not fetch from my trusted metadata."

**Why it's true:**
- `AddJwtBearer` with `Authority` downloads `/.well-known/openid-configuration`, then the JWKS, and sets issuer and signing keys. `Audience` turns on audience validation. That is what my POC uses.
- `MapInboundClaims = false` keeps claim names like `sub` and `scope` as they are in the token, instead of .NET's long URI names. The POC does this.
- `RequireHttpsMetadata = false` in the POC because the sandbox Keycloak is HTTP. In production it must be true.
- In Keycloak, the `aud` claim of an access token needs an audience mapper. Without it audience validation fails or you are tempted to turn it off. The POC configured an audience mapper so `aud` is `ec-api`.
- Entra ID differences: `scp` for scopes, `roles` for app roles, `oid` for stable user ID, audience like `api://<app-id>`. Cognito access tokens have no `aud`, they carry `client_id`.
- Also check token type if your IdP supports it (`typ` of `at+jwt`, RFC 9068). Verify support per IdP.
- Metrics: count auth failures by reason (expired, bad audience, bad signature). A spike in expired means a refresh problem. A spike in bad signature means attack or key rotation trouble.

```csharp
.AddJwtBearer(o =>
{
    o.Authority = cfg["Auth:Authority"];       // issuer and JWKS discovery
    o.Audience  = cfg["Auth:Audience"];        // aud must contain ec-api
    o.RequireHttpsMetadata = true;             // false only in the sandbox
    o.MapInboundClaims = false;
    o.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true, ValidateAudience = true,
        ValidateLifetime = true, ValidateIssuerSigningKey = true,
        RequireSignedTokens = true, RequireExpirationTime = true,
        ValidAlgorithms = new[] { SecurityAlgorithms.RsaSha256 },   // explicit allow list
        ClockSkew = TimeSpan.FromSeconds(30)                          // default is 5 minutes
    };
});
```

**More:** notes [2_Demo-Api-JWT-Validation, section 4 (what the API checks on every request)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md), [8 Implementation plan, IdP differences table](../../05_Auth-And-Security/Auth/8_Implementation-Plan.md), [Keycloak setup, audience mapper](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md). Code: [Program.cs lines 21 to 29](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs). Background: [21-JWT-Authentication.md](../../../../OneNote-Notes/DotNet/21-JWT-Authentication.md).

**Trap:** *"Why is a 5 minute clock skew a problem with a 5 minute token?"* → "Because the default skew is added to expiry, so a 5 minute token can be accepted for up to 10 minutes. I tighten it and keep server clocks in sync with NTP."

---

## 7. 401 vs 403: give me an example where choosing the wrong one leaks information.

**Say it:**
"401 means I do not know who you are: no token, bad token, expired. 403 means I know who you are, and you are not allowed. The leak happens with 403 on resources. If a user asks for `/cases/42` and it belongs to someone else, returning 403 tells them case 42 exists. Returning 404 for both 'does not exist' and 'not yours' tells them nothing, so they cannot enumerate IDs. The same idea applies to login: 'user not found' vs 'wrong password' leaks which emails are registered, so use one generic message. Rule I follow: use 401 for authentication failures with a `WWW-Authenticate` header, 403 when the caller is authenticated and the action is allowed to be known but is forbidden, like a missing scope or an admin-only endpoint, and 404 when even the existence of the resource is private."

**Why it's true:**
- Honest finding in my own POC: `GET /cases/{id}` returns 404 if the case is missing and 403 if it belongs to another user. That distinction leaks existence. It is fine for a demo, but in production I would return 404 for both, or load the case with an ownership filter so a foreign case is simply not found.
- Scope-based 403 does not leak data: "you lack `case.write`" says nothing about a specific record.
- Expired token vs invalid token: both 401, with `WWW-Authenticate: Bearer error="invalid_token"`. Detailed error text is for logs, not for the client. The POC shows the expired-token header in the 401 case.
- Rate limit failed logins and return similar timing, so response time does not reveal valid users.
- Log the real reason (with user ID and correlation ID) so support can debug while the client sees the safe response.

```csharp
// Production-safe: the query itself hides other people's data, so "not yours" and "missing" look the same
var item = await db.Cases.AsNoTracking()
    .Where(c => c.Id == id && (c.OwnerId == userId || isAdmin))
    .SingleOrDefaultAsync(ct);
return item is null ? Results.NotFound() : Results.Ok(item);
```

**More:** notes [4_Authorization-401-vs-403, section 1](../../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md), [6_Case-Write-And-Ownership, section 5 (endpoints)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md), [Broken access control](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md). Code (shows 404 vs 403): [CasesController.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs).

**Trap:** *"Should an expired token return 403 since the user is known?"* → "No, 401. The token is no longer proof of identity, and 401 tells the client to refresh or re-login."

---

## 8. Service-to-service calls: client credentials vs forwarding the user token. When is each correct?

**Say it:**
"It depends on whose authority the call carries. Client credentials is for when the service acts as itself: a background worker, a scheduled job, a system integration. The service authenticates to the IdP with its client ID and secret, gets an access token for its own identity, caches it until shortly before expiry, and attaches it with a `DelegatingHandler`. There is no user. Forwarding the user token is for when the downstream service must know the user and enforce their permissions, like a gateway calling the case service. The risk is the confused deputy problem and audience: the token was issued for the first API, so the downstream may reject it, or accept it too broadly. The cleaner option is token exchange, OAuth 2.0 token exchange (RFC 8693) or the on-behalf-of flow, where the service swaps the user's token for a new one with the right audience and a reduced scope. For asynchronous work, like messages on a queue, I do not forward the token, because it will have expired. I carry the user and tenant ID as message headers and let the consumer act under its own service identity."

**Why it's true:**
- In the POC the worker gets a token with `grant_type=client_credentials`, caches it, refreshes 30 seconds before expiry, and uses a `SemaphoreSlim` with double-check so only one caller fetches. Result in my notes: 200 on `/cases`, 403 on `/admin/ping`, since the service client has no admin role.
- The secret is the only proof of identity, since no human or PKCE is involved. Keep it in a vault, rotate it, never log it. Better still: managed identity or certificate or workload identity federation, so there is no secret to leak.
- Service tokens need least privilege: specific scopes and audience per target API.
- Do not mix: if a user-facing request needs an audit trail with the user, forward or exchange. If it is system work, use client credentials and log the reason.
- Queue consumers do not validate JWTs. The broker is the trust boundary: per-service broker credentials and propagated context headers, as in the plan.
- Zero trust: even internal calls validate tokens. The gateway check does not replace the API check (defense in depth).

```csharp
// One typed client, token handled by the handler
builder.Services.AddSingleton<ServiceTokenProvider>();
builder.Services.AddTransient<BearerTokenHandler>();
builder.Services.AddHttpClient("cases-api", c => c.BaseAddress = new Uri(cfg["CasesApi:Url"]!))
       .AddHttpMessageHandler<BearerTokenHandler>();
```

**More:** notes [6 Client credentials (section 5 why the secret is mandatory, section 6 acting for a user)](../../05_Auth-And-Security/Auth/6_OAuth2-Client-Credentials.md), [3-Api-To-Api overview and results](../../05_Auth-And-Security/Auth/3-Api-To-Api/1_Overview-And-Setup.md), [Token cache and handler](../../05_Auth-And-Security/Auth/3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md), [8 Plan, cross-cutting (RabbitMQ auth)](../../05_Auth-And-Security/Auth/8_Implementation-Plan.md). Code: [ServiceTokenProvider.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs), [BearerTokenHandler.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/BearerTokenHandler.cs). Token exchange is not built in the POC.

**Trap:** *"Why not forward the user's token everywhere, it is simpler?"* → "Audience and scope get too broad, tokens expire in async flows, and a compromised service could replay a user's token to any API that trusts it."

---

## 9. Resource-based authorization: a user can edit only their own cases. Where is that rule enforced and how do you avoid IDOR?

**Say it:**
"Scope and role checks say what kind of caller this is, and they cannot say 'is this case theirs', since that needs the actual record. So the rule is enforced on the server, after loading the resource, with a resource-based authorization handler in ASP.NET Core: `IAuthorizationService.AuthorizeAsync(user, resource, policy)`. The handler compares the user's ID from the validated token with the case owner, with an admin exception. To avoid IDOR, insecure direct object reference, I follow a few rules. The owner on create comes from the token, never from the request body. The user and tenant always come from the token, not from the URL or body. Queries are scoped by owner or tenant, ideally with an EF Core global query filter, so a forgotten check cannot leak data. List endpoints filter too, not only get-by-id. And random GUIDs are a nice extra, but they are not security, the check is. I also write tests that call each endpoint as user B against user A's data."

**Why it's true:**
- Verified in the POC: `Create` sets owner from `User.FindFirst(ec_user_id)`, never from the body. `Get` loads the case and calls `AuthorizeAsync` with the `CaseOwner` policy. `List` returns all for admin, only own for others. My notes record: akshay 200, bob 403, admin 200.
- Gap to fix in production: after the single get-by-id check, I would also add the ownership filter in the query, or return 404 (question 7).
- Defense in depth: handler for the business rule, global query filter for tenant and owner isolation, database row-level security as a third layer for sensitive data.
- Update and delete need the same check. Mass assignment is a cousin of IDOR: do not bind an `OwnerId` or `TenantId` from the request model.
- Background jobs and message consumers must also carry the tenant and user context, or they bypass filters.

```csharp
public sealed class CaseOwnerHandler : AuthorizationHandler<CaseOwnerRequirement, CaseItem>
{
    protected override Task HandleRequirementAsync(AuthorizationHandlerContext ctx, CaseOwnerRequirement req, CaseItem c)
    {
        var userId = ctx.User.FindFirst(AuthClaims.UserId)?.Value;
        if (ctx.User.HasClaim(AuthClaims.Role, "admin") || (userId is not null && userId == c.OwnerId))
            ctx.Succeed(req);
        return Task.CompletedTask;
    }
}

// EF Core: tenant isolation that cannot be forgotten
modelBuilder.Entity<Case>().HasQueryFilter(c => c.TenantId == _tenant.Id);
```

**More:** notes [6_Case-Write-And-Ownership (the rule and test results)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md), [Broken access control](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md), [Multi-tenancy, section 6 tenant claim in auth](../../02_Database/15_Multi-Tenancy.md). Code: [CaseOwnerHandler.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/CaseOwnerHandler.cs), [CasesController.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Controllers/CasesController.cs). The global query filter snippet is illustrative.

**Trap:** *"Use GUIDs so nobody can guess IDs, done?"* → "Unguessable IDs reduce enumeration but leak through logs, emails, shared links. The server-side ownership check is the actual control."

---

## 10. 🧠 Where is the signing key, how do you rotate it, and what does your API do during rotation (JWKS)?

**Say it:**
"The private signing key lives at the identity provider, never in my API. In Keycloak it is a realm key, in Entra ID and others it is managed by the service, ideally backed by an HSM or a key vault. The API only has public keys, which it fetches from the JWKS endpoint advertised in the discovery document. Each token header carries a `kid`, so the API picks the matching public key. Rotation is a rolling process. First publish the new key in the JWKS but keep signing with the old one. Then switch signing to the new key. Keep the old public key published until every token signed with it has expired, at least the maximum token lifetime. Then remove it. My API handles this by caching the JWKS, and when it sees an unknown `kid`, it refreshes the keys once, rate limited, then validates. The built-in `JwtBearer` configuration manager does this. If a key is compromised, I rotate immediately, remove the old key, and accept that tokens signed with it fail, which forces re-login."

**Why it's true:**
- The configuration manager caches metadata and refreshes periodically (automatic refresh about every 12 hours, and a minimum refresh interval of about 5 minutes for on-demand refresh). Verify exact defaults for your version of `Microsoft.IdentityModel`.
- On an unknown `kid`, the handler requests a metadata refresh, so a normal rotation costs at most one failed request, which then succeeds on retry. If the IdP is down at that moment, cached keys keep working.
- Never hard-code or copy the public key into config. That breaks at the first rotation. Use the `Authority`.
- Symmetric signing (HS256) means every validator holds the secret, so any API could forge tokens. Prefer asymmetric (RS256 or ES256).
- Monitor: alert on spikes in signature validation failures and on failure to fetch JWKS.
- Keep key rotation in a runbook with a test environment drill. Keycloak lets you add a new key provider with higher priority, then disable the old one later.
- Note: Keycloak's refresh token in my notes uses `HS512` as an internal detail, and only Keycloak reads it.

```csharp
// The Authority gives you discovery + JWKS + rotation handling for free
o.Authority = "https://idp.example.com/realms/ecommerce";
// If you must tune: the metadata is cached and refreshed through ConfigurationManager
o.RefreshOnIssuerKeyNotFound = true;                    // default true: unknown kid triggers a refresh
o.AutomaticRefreshInterval = TimeSpan.FromHours(12);    // verify default for your package version
```

**More:** notes [Keycloak setup (realm, clients, token claims)](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md), [2_Demo-Api-JWT-Validation (Authority finds the public keys)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md), [Token expiry note (HS512 refresh token detail)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md), [Secrets](../../05_Auth-And-Security/Security-Basics/06_Secrets.md). Key rotation itself is not exercised in the POC.

**Trap:** *"What if the IdP is down when a new kid appears?"* → "Tokens with the new key fail until JWKS can be fetched. Tokens with known keys still work from cache. That is why I keep the old key published during rotation and monitor JWKS fetch errors."

---

## 11. Scopes vs roles vs claims vs policies in ASP.NET Core: how do you model permissions for a multi-tenant SaaS?

**Say it:**
"Four different things. A claim is any fact in the token, like `sub`, `tenant_id`, `email`. A scope is what the client app may do on the user's behalf, such as `case.read` or `case.write`. It limits the app, not the user. A role is a kind of user, like admin or agent, a coarse grouping of permissions. A policy is the ASP.NET Core rule that evaluates claims, and optionally a resource, and decides yes or no. For multi-tenant SaaS, I keep the token small: user ID, `tenant_id` from the login, and a few coarse scopes and roles. A user can have different roles in different tenants, so fine-grained permissions come from the server: a membership table of user, tenant and role, mapped to permissions and cached. I use a `[HasPermission("case.edit")]` attribute with a handler that checks the permission set for the tenant in the route against the token's tenant. Then resource rules, like ownership, on top. Everything is tenant-scoped, including the EF Core query filter and cache keys."

**Why it's true:**
- The POC maps IdP-specific shapes to internal claims `ec_scope`, `ec_role`, `ec_user_id` in a claims transformation, so policies do not depend on Keycloak. Swapping to Entra ID touches that one class.
- Do not put hundreds of permissions in the token. Header size limits (around 8 KB in many servers) and permission changes would need new tokens. Resolve on the server and cache.
- With many permissions, a custom `IAuthorizationPolicyProvider` builds a policy from the attribute name on demand, so no registration list is needed.
- Tenant rule: the tenant comes only from the validated token, never from the client. If the URL tenant differs from the token tenant, reject.
- Scope checks answer "may this app do this?", role and permission checks answer "may this user do this?", and ownership answers "may they touch this record?". All three apply.
- B2B reality: one user can belong to several tenants. Then either issue a token per tenant selection, or use a `tenant_id` claim per session plus a switch-tenant flow.

```csharp
public sealed record PermissionRequirement(string Permission) : IAuthorizationRequirement;

public sealed class PermissionHandler(IPermissionStore store, ITenantAccessor tenant)
    : AuthorizationHandler<PermissionRequirement>
{
    protected override async Task HandleRequirementAsync(AuthorizationHandlerContext ctx, PermissionRequirement req)
    {
        var userId = ctx.User.FindFirst("sub")?.Value;
        var tokenTenant = ctx.User.FindFirst("tenant_id")?.Value;
        if (userId is null || tokenTenant is null || tokenTenant != tenant.RouteTenantId) return;   // tenant mismatch => deny

        var perms = await store.GetPermissionsAsync(userId, tokenTenant);   // cached, tenant-scoped
        if (perms.Contains(req.Permission)) ctx.Succeed(req);
    }
}
```

**More:** notes [4_Authorization-401-vs-403, sections 2 and 5 (claims transformation, 100 permissions, `[HasPermission]`)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md), [9 Keycloak setup, section 3 role vs scope vs audience](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md), [Multi-tenancy, tenant claim and query filter](../../02_Database/15_Multi-Tenancy.md). Code: [KeycloakClaimsTransformation.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/KeycloakClaimsTransformation.cs), [AuthClaims.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/AuthClaims.cs), [Program.cs policies](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Program.cs). The `HasPermission` handler above is illustrative: the multi-tenancy step (plan step 9) is not built in the POC.

**Trap:** *"Why not put all permissions in the JWT, so no DB call?"* → "Token bloat, and stale permissions until expiry. A cached lookup is cheap, and permission changes apply within the cache TTL."

---

## 12. Refresh token reuse detection: what is it and why does it matter?

**Say it:**
"With refresh token rotation, every refresh returns a new refresh token and the old one becomes invalid. Reuse detection is what happens when someone presents an old, already used refresh token. That means two parties have the same token family: the real user and a thief. The IdP cannot tell which is which, so it treats it as theft and revokes the whole family, so the session ends and everyone must log in again. It matters because a refresh token is the long-lived credential, it can mint access tokens for days. Without rotation and reuse detection, a stolen refresh token can be used quietly for the whole session lifetime. With them, the thief and the user collide on the next refresh, and the theft turns into a forced re-login. The downside is false positives: two tabs or a retry after a network error can send the same token twice. I handle that with a small reuse leeway at the IdP, a single refresher, or a BFF."

**Why it's true:**
- In Keycloak this is a realm setting: Revoke Refresh Token on, Refresh Token Max Reuse at 0. By default, the old token still works. This is in my notes as a setup step.
- Status honesty: in my notes the rotation and reuse detection test is written but marked "not yet run". The expected result (`400 invalid_grant` for the replayed token) is the documented expectation. Say 'I have the setup and test plan', not 'I tested it'.
- Network failure case: client sends the refresh, the server rotates, the response is lost, the client retries the old token and looks like a thief. A short grace window (some IdPs offer it) or idempotent refresh handling helps.
- OAuth security best practice recommends sender-constrained refresh tokens or rotation for public clients. Confidential clients with client authentication are less exposed.
- Detection is only useful if someone looks: log and alert on reuse events, since each one is a possible compromise.

```bash
# Test plan from my notes
curl -X POST http://localhost:8180/realms/ecommerce/protocol/openid-connect/token \
  -d grant_type=refresh_token -d client_id=web-client -d refresh_token=<RT1>
# expected after RT1 was already used once: 400 invalid_grant
```

**More:** notes [7 Refresh token, section 3 (rotation, reuse detection)](../../05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md), [Token expiry and refresh, section 4 (Keycloak settings and 20-minute test, not yet run)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md), [Auth roadmap row 4 (status)](../../05_Auth-And-Security/Auth/0_Auth-RoadMap.md).

**Trap:** *"Does reuse detection stop the attacker's first use?"* → "No. The attacker may get one set of tokens if they refresh first. It detects the collision when the second party refreshes, and then kills the family. That is why access tokens stay short."

---

## 13. Single sign-on across several of your apps: how does it work end to end?

**Say it:**
"SSO works because there is one identity provider session, and each app is a separate client of it. The user opens app A, which has no session, so it redirects the browser to the IdP's authorize endpoint. The user logs in once, and the IdP sets its own session cookie on its own domain. The IdP redirects back to app A with a code, and app A exchanges it for tokens. Later the user opens app B. App B redirects to the same IdP. The browser sends the IdP cookie, the IdP sees a valid session, skips the login screen and immediately redirects back to app B with a code. So the user logs in once, and each app gets its own tokens, with its own client ID, redirect URI and audience. Logout is the harder part: app A signs out locally and calls the IdP's end-session endpoint, and other apps either find out through front-channel or back-channel logout, or at their next token refresh, when the IdP session is gone."

**Why it's true:**
- The IdP session lifetime governs SSO: in Keycloak the SSO session idle (30 minutes by default) and max (10 hours by default), per my notes. A refresh keeps the idle timer alive, and when the SSO session ends, refresh fails and the user must log in again. The POC's BFF handles that by rejecting the principal and signing out.
- Apps with different security needs can force re-authentication with `prompt=login` or `max_age`, and step-up MFA through `acr` values.
- Each app validates its own tokens (issuer, audience) as in question 6. SSO is about the login session, not about sharing tokens between apps.
- Third-party cookie blocking can break silent iframe-based SSO checks. That is why modern flows use top-level redirects, and why `prompt=none` iframes are unreliable.
- Back-channel logout: the IdP sends a signed logout token to each app's endpoint, which then ends that app's session. Front-channel logout uses iframes and is less reliable.
- In the sandbox, the SPA client (`web-client`) and the BFF client (`bff-client`) are both clients in the same Keycloak realm `ecommerce`, which is the setup that enables SSO. I have not specifically tested two-app SSO or back-channel logout. Describe the flow, do not claim a test.
- Federation to a corporate IdP (SAML or OIDC) works the same way: the realm becomes a broker.

```csharp
// App B only needs its own OIDC client registration; the IdP cookie makes the login silent
.AddOpenIdConnect(o =>
{
    o.Authority = "https://idp/realms/ecommerce";
    o.ClientId = "app-b";
    o.ResponseType = "code"; o.UsePkce = true;
    // o.Prompt = "login";   // force a fresh login for sensitive areas
});
```

**More:** notes [2 OAuth2 vs OIDC vs JWT, section 6 and 7 (what to register at the IdP)](../../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md), [9 Keycloak setup (realm, clients)](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md), [BFF note section 4 logout](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md), [Token expiry (SSO session idle and max)](../../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md). Code: [Demo.Bff AuthController.cs (login and logout)](../../../../AuthPoc/2-Browser-Bff-Api/Demo.Bff/Demo.Bff/Controllers/AuthController.cs).

**Trap:** *"User logged out of app A, is app B logged out?"* → "Not automatically. App B has its own session until it receives a back-channel logout or its tokens fail to refresh. That is why I configure back-channel logout and keep access tokens short."

---

### Quick recall
OAuth2 = authorization (keycard), OIDC = authentication on top (ID token), JWT = format. SPA: Code + PKCE, no implicit, because URLs leak tokens; PKCE does not stop XSS. BFF keeps tokens on the server and gives the browser an HttpOnly cookie; guard with SameSite plus a custom CSRF header; use a server-side ticket store in production. Revoke a JWT: short lifetime, kill refresh token and session at the IdP, deny list by `jti` or valid-after timestamp for sensitive paths, or opaque tokens. Access 5 to 15 minutes, refresh rotated with idle and absolute caps. Validate signature (JWKS by `kid`, allowed algorithms), issuer, audience, lifetime, small clock skew. 401 unknown caller, 403 forbidden, 404 when existence is private (my POC returns 403 for foreign cases, fix for production). Client credentials for service identity, token exchange or on-behalf-of for user context, headers not tokens on queues. Resource rules via `AuthorizeAsync` plus query filters, owner from token. Keys live at the IdP, rotate by publish new, switch, retire old after max token lifetime; API refreshes JWKS on unknown `kid`. Token small, permissions server-side, tenant from token only. Reuse detection turns a stolen refresh token into a forced re-login. SSO is one IdP session, many clients.

Next: Topic 14, Messaging: RabbitMQ, Outbox, Inbox, Saga.
