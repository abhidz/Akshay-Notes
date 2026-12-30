# 3. OAuth2 Grant Types (overview: how a Client gets a token)

> Previous: [2 OAuth2 vs OIDC vs JWT](2_OAuth2-vs-OIDC-vs-JWT.md) | Roadmap: [0 Auth roadmap](0_Auth-RoadMap.md)

---

## 1. What is a grant type

The procedure a **Client** (the app asking for a token, e.g. Angular) follows to get an access token from Keycloak. It depends on two questions:

- Is there a human?
- Can the Client keep a secret? (see [2, section 5](2_OAuth2-vs-OIDC-vs-JWT.md))

Hotel view: different ways to get a keycard at reception.

---

## 2. Grants we use (each has its own note)

| Grant | Human? | Client type | Our case | Hotel | Note |
|---|---|---|---|---|---|
| Authorization Code + PKCE | Yes | Public | Angular to Gateway (Phase A) | Guest logs in at reception. Reception never hands the card to a stranger. | [4](4_OAuth2-AuthCode-PKCE.md) |
| Authorization Code (with `client_secret`) | Yes | Confidential | BFF (Phase B) | Same, but a trusted concierge desk collects the card for the guest. | [5](5_OAuth2-BFF-AuthCode-With-Secret.md) |
| Client Credentials | No | Confidential | SalesService to EC.Api | Staff show their own badge and get a service card. No guest involved. | [6](6_OAuth2-Client-Credentials.md) |
| Refresh Token | Continues a login | Either | Angular, after the access token expires | Renewing the card without a new passport check. | [7](7_OAuth2-Refresh-Token.md) |

Authorization Code idea: the user's password only ever goes to **Keycloak's login page**. The Client gets back a short-lived **code**, then swaps it for tokens by a direct call to Keycloak.

---

## 2a. Side by side (which flow for which app)

| | SPA / mobile | BFF | API to API |
|---|---|---|---|
| Flow | Authorization Code + PKCE | Authorization Code | Client Credentials |
| Human logs in? | Yes | Yes | No |
| Client type | Public | Confidential | Confidential |
| Proves the app's identity with | PKCE (no secret) | `client_secret` | `client_secret` |
| PKCE? | **Required** | Recommended (extra safety) | No (no browser, no redirect, no code to steal) |
| Who holds the tokens | The browser app | The BFF server | The calling service |
| ID token issued? | Yes | Yes | No |
| What the API receives | Bearer access token | Bearer access token | Bearer access token |

The last row is the same in all three: **the API always gets only the access token.** The flows differ only in how the Client gets it.

Two cases that are not separate grants:

- **API calls another API on behalf of a logged-in user:** forward the user's token, or use token exchange. Client Credentials would give the service's identity, not the user's.
- **Refresh token:** not a login. A direct call from the app to Keycloak, so no PKCE either (see [7](7_OAuth2-Refresh-Token.md)).

---

## 3. Dead grants (never use)

| Grant | Why it existed | Why it is dead |
|---|---|---|
| Implicit | SPAs had no safe way to swap a code | Access token travels in the URL, so it leaks via browser history, logs and referrer headers. PKCE solved the original problem. |
| Password (ROPC) | Client collects username and password itself | The Client sees the password. No MFA, no SSO, and users get trained to type passwords into random apps. |

OAuth 2.1 removes both. The full reason Implicit is dead (token in a URL vs a code swapped on a hidden call) is in [4, section 4](4_OAuth2-AuthCode-PKCE.md).

Valid but not used here: **Device Code** (login on a TV or CLI by entering a code on another device), for devices with no browser.

---

## 4. Decision rule

```mermaid
flowchart TD
    Q{Is there a human user?}
    Q -- No --> CC[Client Credentials<br/>client_id + client_secret]
    Q -- Yes --> S{Can the Client keep a secret?}
    S -- "No (SPA, mobile)" --> PK[Auth Code + PKCE]
    S -- "Yes (server side, BFF)" --> AC[Auth Code + client_secret]
```

No human: Client Credentials. Human: Authorization Code. No secret: add PKCE.

---

## 5. Doubts cleared

| Doubt | Answer |
|---|---|
| "Can the client keep a secret?" means whose secret? | The `client_secret` of the **app that starts the login** (Client). Not the human's password. |
| Which secret is it, and does Keycloak return it? | Keycloak generates it **once at client registration**. An admin copies it into the server-side config. It is not returned during login. |
| How do we know if a client can keep a secret? | We decide from where the code runs. Server the user cannot open = confidential. Browser or phone = public. In Keycloak: Client authentication ON = confidential, OFF = public. |
| Human present: which secrets exist? | The user's password (typed at Keycloak only) and, for confidential clients, the app's `client_secret`. Public clients use a one-time PKCE `code_verifier` instead. |
| "Client" means Angular or API? | It is a role: whoever **asks for** the token. The API that **checks** the token is the Resource Server. Same app can be both in different moments. |
| Browser/mobile to API = Auth Code + PKCE, API to API = Client Credentials, browser to BFF = Auth Code with secret? | First two are right. Third is wrong: the BFF is the Client, and browser to BFF is a session cookie. See [5](5_OAuth2-BFF-AuthCode-With-Secret.md). |
