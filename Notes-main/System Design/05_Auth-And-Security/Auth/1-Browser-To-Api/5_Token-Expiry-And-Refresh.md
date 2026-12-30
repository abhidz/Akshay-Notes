# 5. Token Expiry and Refresh Token

Back to [1_Overview-And-Flow.md](1_Overview-And-Flow.md). Concept: [../7_OAuth2-Refresh-Token.md](../7_OAuth2-Refresh-Token.md).

Code: [app.module.ts#L25-L28](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.module.ts#L25-L28).

---

## 1. The problem (case D, we reproduced it)

Access token lives 5 minutes. With renewal off, the interceptor still attached the expired token, so after expiry every `/whoami` returned **401**:

```
WWW-Authenticate: Bearer error="invalid_token", error_description="The token expired at ..."
```

In the real world the user is mid-work and every call starts failing. Without a fix they would have to log in every 5 minutes.

To test quickly, lower Keycloak Realm settings, Tokens, Access Token Lifespan (we left it at 5 minutes, so the renewal appeared at about 4.5 minutes).

Do not reload the page while waiting. On reload `checkAuth()` sees the expired token and shows you as logged out, so you would see the Login button instead of the 401.

---

## 2. The fix: config only, in Angular

The API does not refresh anything. It only validates the token it gets. The client does the refresh.

[app.module.ts#L25-L28](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/src/app/app.module.ts#L25-L28):

```ts
silentRenew: true,
useRefreshToken: true,
renewTimeBeforeTokenExpiresInSeconds: 30,
ignoreNonceAfterRefresh: true,
```

| Setting | Meaning |
|---|---|
| `useRefreshToken: true` | Renew with `POST /token`, `grant_type=refresh_token`. Back-channel call, no iframe, no login page |
| `silentRenew: true` | The library checks in the background and renews automatically |
| `renewTimeBeforeTokenExpiresInSeconds: 30` | Renew 30 seconds before expiry. It fires before expiry, not after login |
| `ignoreNonceAfterRefresh: true` | See below |

### `ignoreNonceAfterRefresh`

- At login the app sends a random `nonce`, Keycloak copies it into the id token, the app checks it matches. This stops replay of an old id token.
- A refresh is a back-channel call with no authorize URL, so the app sends no fresh nonce. The new id token from Keycloak still carries a nonce, and the library's check would reject it.
- The flag skips that comparison for the id token returned by a refresh. Safe, because the call goes directly to Keycloak with the refresh token and no redirect is involved. The nonce check at first login is untouched.

---

## 3. What the refresh looks like (Network tab)

Filter: `token`.

Request `POST http://localhost:8180/realms/ecommerce/protocol/openid-connect/token`:

| Field | Value |
|---|---|
| `grant_type` | `refresh_token` |
| `client_id` | `web-client` |
| `refresh_token` | the refresh token |
| `code`, `code_verifier` | not present |

Response:

| Field | Value | Meaning |
|---|---|---|
| `access_token` | new JWT, `expires_in: 300` | New short-lived token for the API |
| `refresh_token` | new value, `refresh_expires_in: 1800` | Each refresh gives a fresh 30 minutes (sliding SSO idle timeout) |
| `id_token` | new | Same user |
| `auth_time` in tokens | unchanged | The user did not log in again |

Facts:

- The refresh token is also a JWT (`alg: HS512`, `typ: Refresh`), but only Keycloak can use it. Its `aud` is the Keycloak realm URL. The API never sees it. Only the access token goes to the API.
- Session ends when the SSO session idle timeout runs out (30 minutes by default), the SSO session max is hit (10 hours by default), or the user logs out. Then the refresh fails and the user logs in again.

---

## 4. Rotation and reuse detection (test, not yet run)

Concept: [../7_OAuth2-Refresh-Token.md](../7_OAuth2-Refresh-Token.md) section 3. Keycloak issues a new refresh token on every refresh (section 3 above), but by default the old one still works. Reuse detection is a realm setting that you have to turn on.

Setup: Keycloak Realm settings, Tokens:

| Setting | Value | Why |
|---|---|---|
| Revoke Refresh Token | On | A refresh token can be used once. Using it again fails |
| Refresh Token Max Reuse | 0 | No second use allowed |

Test (about 20 minutes):

1. Log in from Angular. In the Network tab, copy the `refresh_token` from the first `/token` response. Call it **RT1**.
2. Wait for silent renew (or call refresh manually with RT1). The response gives **RT2**. RT1 is now spent.
3. Replay RT1 with curl:
   ```
   curl -X POST http://localhost:8180/realms/ecommerce/protocol/openid-connect/token \
     -d grant_type=refresh_token -d client_id=web-client -d refresh_token=<RT1>
   ```
4. Expected: `400 invalid_grant` (the token is no longer valid or reuse exceeded).
5. Then try RT2. Expected: it also fails, because Keycloak treats the replay as theft and ends the session. The user, and the thief, both have to log in again. Note what you actually see here and correct this line if it differs.

Why it matters: the thief and the real user both hold a token from the same family. Whoever refreshes second trips the check, so a stolen refresh token cannot be used quietly for days.

Trade-off to remember: with rotation on, two tabs refreshing at the same moment can trip reuse detection and log the user out. A small `Refresh Token Max Reuse` (1 or 2) or one tab doing the refresh avoids that. Interview one-liner: rotation limits the damage of a stolen refresh token, reuse detection turns a theft into a forced re-login.

---

## 5. Limitation

In this setup the browser JavaScript holds both the access token and the refresh token. An XSS attack can steal both, and the refresh token is the long-lived one. That is the motivation for the BFF approach (`2-Browser-Bff-Api`), where tokens stay on the server and the browser only gets a cookie.

---

## 6. Short summary

| | Access token | Refresh token |
|---|---|---|
| Sent to | The API | Keycloak only |
| Lifetime here | 5 minutes | 30 minutes, sliding |
| If stolen | Useful for 5 minutes | Can mint new access tokens |
