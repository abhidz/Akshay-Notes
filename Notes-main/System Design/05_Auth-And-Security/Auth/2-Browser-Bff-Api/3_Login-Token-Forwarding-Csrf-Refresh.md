# 3. Browser-Bff-Api: Login, token forwarding, CSRF, refresh

Back to [../0_Auth-RoadMap.md](../0_Auth-RoadMap.md). Previous: [2_Boilerplate-3-Apps-YARP.md](2_Boilerplate-3-Apps-YARP.md). Concept: [1_Concept-And-Flow.md](1_Concept-And-Flow.md).

Code: [AuthPoc/2-Browser-Bff-Api/](../../../../../AuthPoc/2-Browser-Bff-Api/). The boilerplate now has real auth: the browser only holds a cookie, the BFF holds the tokens, `Demo.Api` validates a JWT.

---

## 1. The flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Demo.Bff (5140)
    participant K as Keycloak (8180)
    participant A as Demo.Api (5130)
    B->>F: GET /bff/login (navigation)
    F-->>B: 302 to Keycloak (code + PKCE)
    B->>K: login page, user signs in
    K-->>B: 302 to localhost:5140/signin-oidc?code=...
    B->>F: /signin-oidc
    F->>K: code + client_secret -> tokens
    F-->>B: Set-Cookie bff.session (tokens inside), 302 to UI
    B->>F: GET /bff/api/weatherforecast (cookie + X-CSRF)
    F->>A: GET /weatherforecast (Authorization: Bearer)
    A-->>F: 200
    F-->>B: 200
```

The browser never sees a token. Network tab shows only `Cookie: bff.session`, no `Authorization` header. The cookie is large and split in chunks because the tokens are stored inside it (`SaveTokens = true`).

---

## 2. Keycloak: `bff-client`

| Setting | Value | Why |
|---|---|---|
| Client authentication | On | Confidential client, gets a secret |
| Flow | Standard flow only | Auth Code. Direct access grants off |
| Valid redirect URIs | `http://localhost:5140/signin-oidc` | Where Keycloak sends the code. Must match exactly |
| Valid post logout redirect URIs | `http://localhost:5140/signout-callback-oidc` | Where Keycloak sends the browser after logout |
| Web origins | empty | Browser never calls Keycloak with XHR |
| Mapper `ec-api-audience` | Included **Custom** Audience = `ec-api`, access token On | Puts `ec-api` into `aud` so `Demo.Api` accepts the token |
| Client scopes | `case.read`, `case.write` as **Default** | Default scopes appear in the token without being requested |

Verified with Clients > bff-client > Client scopes > Evaluate: `aud` = `["ec-api", "account"]`, `scope` has `case.read case.write`, `azp` = `bff-client`, role `customer`.

Secret: not in git. Kept in `appsettings.Development.json` (`Auth:ClientSecret`) for the sandbox. Better: `dotnet user-secrets` or an env var in the git-ignored `launchSettings.json`.

### Keycloak mistakes we hit

| Symptom | Cause | Fix |
|---|---|---|
| Token `scope` had no `case.read` | Scopes were not Default on `bff-client` (Evaluate only adds Default scopes plus the scope parameter) | Client scopes > Setup > set Default |
| `aud` was only `account` | Audience mapper existed but both audience fields were empty (typed in the dropdown, not saved) | Type `ec-api` in **Included Custom Audience**, Save |
| `invalid_request: Invalid parameter: redirect_uri` on login | Redirect URI in Keycloak not saved or not exact | Save exactly `http://localhost:5140/signin-oidc` |
| Logout page "Invalid redirect uri" | Post logout URI was empty, and BFF was sending `localhost:4200/signout-callback-oidc` | See section 4 |

---

## 3. Demo.Bff

| Piece | Where | What it does |
|---|---|---|
| Cookie + OIDC | `Program.cs` | `ResponseType = code`, `UsePkce`, `SaveTokens`, scopes from `Auth:Scopes`. `ResponseMode = query` so `SameSite=Lax` cookies survive the redirect back (form_post would need `None` + Secure) |
| Fixed redirect URIs | `OnRedirectToIdentityProvider` and `...ForSignOut` | Login starts via the Angular proxy (host `localhost:4200`), but Keycloak only knows the BFF's own URLs. We set `RedirectUri` and `PostLogoutRedirectUri` from config |
| `/bff/login`, `/bff/logout`, `/bff/user` | `AuthController` | Login = challenge (browser navigation, not XHR). `user` = 200 with claims or 401. `returnUrl` only accepted if it starts with the UI origin (open redirect protection) |
| `bff-api` policy | `Program.cs` + `AuthorizationPolicy` on the YARP route | Cookie scheme only, so anonymous = **401**. Without this the default challenge is OIDC and the SPA would get a 302 to Keycloak |
| Cookie `OnRedirectToLogin` | `Program.cs` | Returns 401 instead of a redirect |
| Token forward | YARP `AddRequestTransform` | Reads `access_token` from the session, sets `Authorization: Bearer`, removes the browser `Cookie` header |

Cookies ignore the port, so a cookie set by `localhost:5140` is also sent to `localhost:4200` and forwarded by the Angular proxy. That is why login works even though the UI is on 4200.

---

## 4. Logout

`SignOut` on both schemes: clears `bff.session`, then redirects to Keycloak's end-session endpoint with `id_token_hint` (saved because of `SaveTokens`).

Problem: the default `post_logout_redirect_uri` is built from the request host, so it became `http://localhost:4200/signout-callback-oidc`. That is the Angular dev server, not the BFF, so the callback would never be handled. Fix: `Auth:PostLogoutRedirectUri = http://localhost:5140/signout-callback-oidc`. The BFF middleware handles that callback and then redirects to the `RedirectUri` set in `AuthController.Logout` (the UI origin).

---

## 5. Demo.Api

Copied from folder 1: `AddJwtBearer` (authority + audience `ec-api`), `KeycloakClaimsTransformation` (`ec_user_id`, `ec_scope`, `ec_role`), policies, `Cases`, `WhoAmI`, `admin/ping`. `WeatherForecast` now needs `case.read`.

No CORS on `Demo.Api` anymore: only the BFF calls it, server to server.

---

## 6. CSRF

Cookies are sent automatically, so a forged cross-site request would carry the session.

| Defence | How |
|---|---|
| `SameSite=Lax` cookie | Cross-site POST/XHR does not send the cookie |
| Required header `X-CSRF: 1` on `/bff/api/*` | Middleware in `Program.cs` returns 403 without it. Angular `csrfInterceptor` adds it to every `/bff` request. A cross-site page cannot set a custom header without a CORS preflight, which the BFF never grants |

Known gap: `/bff/logout` is a plain GET, so a forged page could log the user out. Low risk, in production make it a POST.

---

## 7. Refresh token (server side)

The access token lives 5 minutes (`exp - iat = 300`). `TokenRefresher.RefreshIfNeeded` runs in the cookie `OnValidatePrincipal` event on every request.

| Case | What happens |
|---|---|
| More than 30 s left | Nothing |
| 30 s or less left | POST to Keycloak token endpoint (`grant_type=refresh_token` + client secret), update `access_token`, `refresh_token`, `expires_at` in the session, `ShouldRenew = true` rewrites the cookie |
| Refresh fails (SSO session ended, token revoked) | `RejectPrincipal` + sign out, next call is 401, Angular redirects to login |

Compare folder 1: there the browser refreshes ([5_Token-Expiry-And-Refresh.md](../1-Browser-To-Api/5_Token-Expiry-And-Refresh.md)). Here the browser never knows.

---

## 8. Angular

`app.component.ts`: on load `GET /bff/user`. 200 shows "Signed in as ..." with Logout and the weather button. 401 shows the Login button. Login and logout are full page navigations to `/bff/login?returnUrl=<origin>` and `/bff/logout`. A 401 from the weather call redirects to login.

---

## 9. Test results

| Test | Expected | Result |
|---|---|---|
| `localhost:5130/weatherforecast` direct | 401 | ✅ |
| Logged in, weather button | 200 | ✅ |
| `/bff/api/whoami` | claims incl. `ec_scope`, `ec_role`, `ec_user_id`, `aud` has `ec-api` | ✅ |
| `/bff/api/admin/ping` as customer | 403 | ✅ |
| Anonymous (incognito) weather call | 401 | ⬜ To re-check with the new code |
| Missing `X-CSRF` header | 403 | ⬜ Not tested |
| Refresh after 5 minutes | still 200, new `iat` | ⬜ Not tested |
| Logout | back to "Not signed in" | ⬜ Fix applied, not tested |

---

## 10. Learnings

- BFF = tokens on the server, cookie in the browser. The risk moves from XSS token theft to CSRF.
- The BFF is the only party that knows the Keycloak redirect URIs, so build them from config, not from the request host (the Angular proxy changes the host).
- `[Authorize]` with an OIDC default challenge redirects. For an API route, authenticate with the cookie only so anonymous calls return 401.
- A Keycloak mapper or scope that is not Default does not show in the token. Always check with Evaluate.
- Same `Demo.Api` code as folder 1. The API does not know whether the token came from a browser or a BFF.
