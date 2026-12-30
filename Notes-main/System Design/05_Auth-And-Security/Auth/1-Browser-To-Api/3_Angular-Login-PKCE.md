# 3. Angular: Login with Code + PKCE

Back to [1_Overview-And-Flow.md](1_Overview-And-Flow.md). Concept: [../4_OAuth2-AuthCode-PKCE.md](../4_OAuth2-AuthCode-PKCE.md).

Code: [app.module.ts](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.module.ts), [app.component.ts](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts), [app.component.html](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.html).

---

## 1. What

A real login: Angular redirects to Keycloak, user signs in there, Angular gets tokens and calls the API with the access token.

## 2. Why a library

We use `angular-auth-oidc-client` (v19, matches Angular 19). It does the PKCE verifier and challenge, `state`, the code exchange, token storage, the interceptor and renewal. Writing that by hand is where security bugs come from.

---

## 3. Config

[app.module.ts#L17-L31](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.module.ts#L17-L31):

```ts
AuthModule.forRoot({
  config: {
    authority: 'http://localhost:8180/realms/ecommerce',
    clientId: 'web-client',
    redirectUrl: window.location.origin,
    postLogoutRedirectUri: window.location.origin,
    responseType: 'code',
    scope: 'openid case.read case.write',
    silentRenew: true,
    useRefreshToken: true,
    renewTimeBeforeTokenExpiresInSeconds: 30,
    ignoreNonceAfterRefresh: true,
    triggerAuthorizationResultEvent: true,
    secureRoutes: ['http://localhost:5169']
  }
})
```

| Setting | Why |
|---|---|
| `authority` | Realm URL. The library reads Keycloak endpoints from its discovery document |
| `clientId` | Must equal the Keycloak client `web-client` |
| `responseType: 'code'` | Authorization Code flow. PKCE `S256` is added automatically |
| `scope` | Optional scopes `case.read` and `case.write` must be asked for explicitly (they are Optional in Keycloak) |
| `redirectUrl` | Must match Keycloak's valid redirect URI (`http://localhost:4200/*`) |
| `secureRoutes` | Only URLs starting with this get the Bearer token |

Refresh settings: see [5_Token-Expiry-And-Refresh.md](5_Token-Expiry-And-Refresh.md).

---

## 4. Component logic

[app.component.ts](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts):

| Method | What | Line |
|---|---|---|
| `checkAuth()` on init | Handles the return from Keycloak (`?code=...&state=...`) and restores the session | [L22](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts#L22) |
| `authorize()` | Start login (redirect to Keycloak) | [L30](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts#L30) |
| `logoff()` | Logout | [L34](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts#L34) |
| `callApi(path)` | `HttpClient.get` to `http://localhost:5169/{path}`, shows status and body | [L37](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.component.ts#L37) |

The page has Login / Logout buttons, three API buttons (`/whoami`, `/cases`, `/admin/ping`), and shows the id token claims and the access token. Later we added `POST /cases` and `GET /cases/{id}` buttons for the ownership test ([note 6](6_Case-Write-And-Ownership.md#6-angular-test-buttons)).

The user info box shows the **id token** (who logged in, for Angular). Roles and scopes are only in the **access token** (for the API).

---

## 5. Interceptor: token added automatically?

Yes, but only for URLs in `secureRoutes`.

[app.module.ts#L34](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.module.ts#L34):

```ts
providers: [provideHttpClient(withInterceptors([authInterceptor()]))],
```

- Runs on every `HttpClient` call.
- If the URL starts with something in `secureRoutes`, it adds `Authorization: Bearer <access token>`. Other URLs get nothing, so the token does not leak to third parties.
- `fetch()` or `XMLHttpRequest` calls bypass it. Use `HttpClient`.
- `callApi()` never touches the token.
- It does not check expiry. It attaches whatever is stored, and the API returns 401 if expired (see [note 5](5_Token-Expiry-And-Refresh.md)).

---

## 6. Login in the Network tab (proof of the PKCE flow)

| Request | What to see |
|---|---|
| `.../openid-connect/auth?...` | `response_type=code`, `client_id=web-client`, `scope=openid case.read case.write`, `code_challenge`, `code_challenge_method=S256`, `state` |
| Back to `localhost:4200/?code=...&state=...` | The code comes in the URL (front channel) |
| `POST .../openid-connect/token` | `grant_type=authorization_code`, `code`, `code_verifier`, `client_id`. Response has `access_token`, `id_token`, `refresh_token`, `expires_in` |
| `GET .../openid-connect/certs` | The browser fetches Keycloak's public keys to verify the id token signature |

The access token we got had: `aud` `["ec-api","account"]`, `azp` `web-client`, `scope` `openid case.read case.write profile email`, `realm_access.roles` including `customer`, 5 minutes lifetime.

---

## 7. Setup problems we hit

| Problem | Cause | Fix |
|---|---|---|
| Visual Studio: "ng is needed to create the project" | VS Angular template needs a global Angular CLI | Created the app from the terminal / template instead. Node v20.18.0 supports Angular 19 |
| `localhost refused to connect` on `:4200` | VS template set `"port": 49320` in `angular.json` | Set the port to `4200` ([angular.json#L80](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/angular.json#L80)) so it matches Keycloak's redirect URI |
| App bound to `127.0.0.1` | Template `start` script `--host=127.0.0.1` | Changed to `--host=localhost` in `package.json`. Keycloak is registered for `localhost` |
| `npm install` errors `EPERM`, `ENOTEMPTY` | Two installs at once plus OneDrive locking files in `node_modules` | Paused OneDrive sync, deleted `node_modules`, one clean `npm install`. Real fix: keep `node_modules` outside OneDrive |
| Unused `jest-editor-support` dependency | VS template leftover, pulled Jest packages | Removed from `package.json` (tests use Karma) |
