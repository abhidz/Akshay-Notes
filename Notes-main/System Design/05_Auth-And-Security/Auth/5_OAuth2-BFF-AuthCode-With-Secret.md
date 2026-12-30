# 5. BFF + Authorization Code with `client_secret` (browser to BFF)

> Overview: [3 Grant Types](3_OAuth2-Grant-Types.md) | Compare with: [4 Auth Code + PKCE](4_OAuth2-AuthCode-PKCE.md)

Used when there is a **human** and the Client is **confidential**. In our plan this is Phase B: a separate `EC.Bff`.

---

## 1. What is a BFF

BFF = Backend For Frontend. A small server of ours between the browser and the Gateway. **The BFF is the OAuth Client**, not the browser.

- Authorization Code + `client_secret` happens between **BFF and Keycloak**.
- Browser to BFF is **not OAuth**. It is a normal **session cookie** (HttpOnly, Secure, SameSite).
- The access token (bearer token) lives on the BFF server. The browser never receives it.

Hotel view: in Phase A the guest holds the keycard himself (Angular holds the token). With a BFF the concierge holds the keycard, the guest only gets a numbered ticket (cookie). On each request the concierge attaches the real keycard and opens the door.

Why: a token in browser JS can be stolen by XSS ("steal the card" = steal the access token, which anyone can use from anywhere until it expires). A token on the server cannot.

Cost: one more component, and session state on the server (needs a shared store once scaled).

Mobile apps usually use Authorization Code + PKCE directly, not a BFF. A BFF is mainly for browser SPAs.

---

## 2. Three different servers

```mermaid
flowchart LR
    B[Browser<br/>Angular] -- "session cookie" --> F[EC.Bff<br/>Client + holds token]
    F -- "Bearer access token" --> G[EC.ApiGateway<br/>front door]
    G -- "Bearer access token" --> A[EC.Api<br/>business logic]
```

| Server | Job | OAuth role | Hotel |
|---|---|---|---|
| EC.Bff | Logs the user in via Keycloak, stores the tokens, swaps cookie for token | Client (confidential, has `client_secret`) | Concierge holding the keycard |
| EC.ApiGateway | Single entry point: routing, JWT validation, CORS, rate limiting | Resource Server | Hotel entrance door |
| EC.Api | Business logic (cases, customers) | Resource Server | Room door |

- **BFF vs Gateway:** the BFF exists only for the browser UI and handles cookie to token. The Gateway sits in front of all backend APIs for any caller.
- **Gateway vs API:** the Gateway routes and does the first token check. EC.Api does the real work and validates the token again (defense in depth).

---

## 3. Flow

Sample values (made up, real ones are long random strings): `CODE-1` = authorization code, `SECRET-1` = `client_secret`, `AT-1` / `IDT-1` / `RT-1` = access / ID / refresh token, `SID-1` = session cookie.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (Angular)
    participant F as BFF (Client, confidential)
    participant K as Keycloak
    participant G as Gateway / API
    B->>F: open app (no session)
    F-->>B: redirect to Keycloak login with client_id (bff-client)
    B->>K: user logs in (username + password + MFA)
    K-->>B: redirect back to the BFF with code (CODE-1)
    B->>F: follows the redirect, BFF now holds CODE-1
    F->>K: swap code for tokens: code (CODE-1) + client_id (bff-client) + client_secret (SECRET-1)
    K-->>F: access token (AT-1) + ID token (IDT-1) + refresh token (RT-1)
    F->>F: keep AT-1, IDT-1, RT-1 in server-side session
    F-->>B: session cookie (SID-1) only, no token sent to browser
    B->>F: API call with cookie (SID-1)
    F->>G: same call with Bearer access token (AT-1)
    G->>G: validate signature, iss, aud, exp (offline)
    G-->>F: data
    F-->>B: data
```

Why no PKCE step here: the `client_secret` (`SECRET-1`) already proves the BFF's identity, and it travels only on the BFF-to-Keycloak back channel. PKCE is still recommended as an extra layer.
