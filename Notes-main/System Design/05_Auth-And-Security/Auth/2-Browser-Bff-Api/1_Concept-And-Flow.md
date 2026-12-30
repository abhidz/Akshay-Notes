# 1. Browser-Bff-Api: Concept and Flow

Concept note. Implemented in the POC: see [2_Boilerplate-3-Apps-YARP.md](2_Boilerplate-3-Apps-YARP.md) and [3_Login-Token-Forwarding-Csrf-Refresh.md](3_Login-Token-Forwarding-Csrf-Refresh.md). The "Planned steps" table below is the original plan.

## The problem it solves

In folder 1 ([1-Browser-To-Api](../1-Browser-To-Api/1_Overview-And-Flow.md)) the Angular app holds the access and refresh tokens in the browser. Any XSS can read them from JS-accessible storage. See [5_Token-Expiry-And-Refresh.md](../1-Browser-To-Api/5_Token-Expiry-And-Refresh.md), the XSS limitation.

## The idea

The browser never sees a token. A server-side component, the BFF (Backend For Frontend), is the OIDC client.

```mermaid
sequenceDiagram
    participant B as Browser (Angular)
    participant F as BFF
    participant K as Keycloak
    participant A as Demo.Api
    B->>F: open app, no session
    F->>K: redirect to login (Code flow, bff-client with a secret)
    K-->>F: code
    F->>K: code + secret -> tokens
    F-->>B: HttpOnly session cookie only
    B->>F: GET /api/cases (cookie)
    F->>A: GET /cases (Authorization: Bearer token, added by YARP)
    A-->>F: 200
    F-->>B: 200
```

| Part | Where it lives | Why |
|---|---|---|
| Access and refresh token | Server side in the BFF | JS can't read them, so XSS can't steal them |
| Session | HttpOnly cookie | Not readable from JS |
| Client | `bff-client`, confidential (has a secret) | The BFF is a backend and can keep a secret, unlike the public `web-client` |
| Forwarding | YARP reverse proxy, `/api/*` becomes `Bearer <token>` | Same idea as `BearerTokenHandler` in folder 3 |

Demo.Api stays unchanged. It still validates a JWT.

## The new risk: CSRF

Cookies are sent automatically by the browser, so a malicious site can trigger a request that carries the cookie. The fixes are the cookie `SameSite` setting and an anti-forgery header check on state-changing requests.

## Planned steps (not done)

| Step | What |
|---|---|
| 1 | Keycloak: `bff-client` (confidential, secret, redirect URIs) |
| 2 | BFF project: cookie + OIDC login, tokens stored server-side |
| 3 | Serve Angular through the BFF, remove token logic from Angular |
| 4 | YARP proxy `/api/*` with the Bearer token |
| 5 | CSRF protection, cookie flags (`HttpOnly`, `Secure`, `SameSite`), check that browser storage holds no tokens |

## When to choose it

Where token theft through XSS is not acceptable, for example banking-style or highly sensitive apps. For other apps a SPA holding short-lived tokens is a common choice.
