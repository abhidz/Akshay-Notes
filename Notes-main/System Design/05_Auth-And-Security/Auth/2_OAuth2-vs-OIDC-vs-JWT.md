# 2. OAuth2 vs OIDC vs JWT (and what must exist at the IdP)

> Previous: [1 Why AuthN / AuthZ](1_Why-AuthN-AuthZ.md) | Roadmap: [0 Auth roadmap](0_Auth-RoadMap.md)

---

## 1. Family tree

```mermaid
flowchart TD
    OIDC[OpenID Connect<br/>AUTHENTICATION layer on top<br/>'who is the user?']
    OA[OAuth 2.0<br/>AUTHORIZATION framework, the base<br/>'may this app access that API?']
    JWT[JWT<br/>a token FORMAT<br/>signed JSON]
    OIDC -->|built on / extends| OA
    OA -. access token is often a .-> JWT
    OIDC -. ID token is always a .-> JWT
```

Read it as a stack: OAuth2 is the base (it came first), OIDC is added on top of it, and both use JWT as the token format.

### Two different orders (common confusion)

"Authentication comes first, then authorization" and "OAuth2 (authorization) is the base, OIDC (authentication) is on top" are both true. They describe different things.

| Question | Answer |
|---|---|
| What happens first when a user logs in? | Authentication (prove who you are), then authorization (what you may access) |
| Which standard was created first? | OAuth2 (2012). It only handled the "keycard" and said nothing about who the user is. |
| Which builds on the other? | OIDC (2014) reuses OAuth2's flows and tokens and adds identity (ID token, `/userinfo`) |

Why OIDC exists: people misused OAuth2 as a login system, because having an access token implied someone had logged in. The access token is not meant to say who the user is, so OIDC added the ID token.

"Base" and "on top" describe how the standards are built on each other, not the runtime order. At runtime one combined login flow runs:

```
Login screen (authenticate: who are you?)
   -> Keycloak issues ID token      (who logged in)     OIDC part
   -> Keycloak issues access token  (what you can do)   OAuth2 part
```

| Term | What it is | Answers | Is it a token? |
|---|---|---|---|
| OAuth 2.0 | Framework / rules for delegated access | May this app call that API on behalf of the user? | No, it defines flows |
| OIDC | OAuth2 + identity layer | Who logged in? | No, it defines the ID token and `/userinfo` |
| JWT | Format of a token (header.payload.signature) | Nothing by itself | Yes, a format only |

Easy to reverse, so remember: **OAuth2 = authorization, OIDC = authentication.**

---

## 2. Hotel analogy

| Hotel | Auth world |
|---|---|
| Guest | User = Resource Owner (the person, e.g. Akshay) |
| Reception desk (checks passport, issues keycard) | Identity Provider / Authorization Server (Keycloak) |
| Passport / ID check | Authentication (OIDC) |
| Keycard (opens only floor 3 and the gym) | Access token (OAuth2) |
| Registration card with your name and room | ID token (OIDC) |
| Door lock on a room | API (Resource Server) |
| Room service staff who act for you | Client (the app asking for a token, e.g. Angular, SalesService) |
| Lock reads the card, never calls reception | JWT validated offline using the public key (JWKS) |

---

## 2a. Vocabulary cheat sheet (when the words blur, look here)

Several words sound alike but are different physical things.

| Term | What it physically is | Who holds it | Sent to |
|---|---|---|---|
| Username + password | The human's login secret | The human | Keycloak login page only |
| `client_id` | The app's public name | The app | Keycloak |
| `client_secret` | The app's password | A confidential app (server side) | Keycloak token endpoint only, never to an API |
| "Client credentials" | The pair `client_id` + `client_secret` = username + password for a **program** | A confidential app | Keycloak |
| Client Credentials **grant** | The procedure that uses that pair to get a token | n/a | n/a |
| Authorization code | One-time ticket from the login redirect | The Client, for seconds | Keycloak token endpoint (swapped for tokens) |
| Access token = **bearer token** = the JWT | The keycard | The Client | The API, as `Authorization: Bearer ...` |
| ID token | Registration card (who logged in) | The Client | Nobody. The app reads it itself. |
| Refresh token | Voucher to renew the keycard | The Client | Keycloak only |
| Session cookie | Numbered ticket, only with a BFF | The browser | The BFF only |

"Bearer" describes **how** the access token is used: whoever bears (holds) it can use it, with no further proof. It is not a different token.

---

## 3. The two tokens

| | Access token | ID token |
|---|---|---|
| Comes from | OAuth2 | OIDC |
| Question | What may the bearer do? | Who logged in? |
| Audience (`aud`) | The API (`ec-api`) | The client app (`web-client`) |
| Who reads it | The API | The client app only |
| Sent to APIs? | **Yes**, as `Authorization: Bearer ...` | **Never** |
| Typical claims | `sub`, `aud`, `scope`, roles, `exp` | `sub`, `name`, `email`, `nonce`, `exp` |
| Hotel | Keycard | Registration card |

Rules that follow from this:

- **Every call to an API carries only the access token** (as `Authorization: Bearer ...`). This is true for UI to API, API to API, and machine-to-machine (SalesService to EC.Api). These last two are the same thing: one backend calling another.
- **The ID token never goes to an API.** It is only for the app that logged the user in (for example Angular reads it to show "Hello Akshay").
- **Machine-to-machine has no human**, so there is no login and no ID token. The service gets its access token using `client_id` + `client_secret` (client credentials). That is plain OAuth2, no OIDC.
- **The audience (`aud`) decides who must accept a token**, not whether the caller is a UI or a service. A token with `aud=ec-api` is for EC.Api.

---

## 4. The four OAuth2 roles

| Role | Who | Hotel |
|---|---|---|
| Resource Owner | The person (user), e.g. Akshay | Guest |
| Client | The app that asks for a token, e.g. Angular, SalesService | Room service staff |
| Authorization Server | Keycloak | Reception |
| Resource Server | EC.Api, Gateway | Door lock |

Two identities, never confuse them:

- **User identity**: who is the human (`sub` of the user).
- **Client identity**: which app is asking (`client_id`, for example `web-client`).

**Client is a role, not a technology.** Angular, SalesService and EC.Api are all just apps. The role depends on what the app does in that moment:

| Moment | Role |
|---|---|
| App asks Keycloak for a token | **Client** |
| App receives a token and checks it | **Resource Server** |

- Angular: always Client (it never receives tokens).
- SalesService: Client.
- EC.Api: Resource Server. It also becomes a Client only if it calls another API with a token of its own.
- Quick test: **asking for the keycard = Client. Checking the keycard at the door = Resource Server.**

**How a Client actually gets a token** (the three flows as sequence diagrams, PKCE, why the code is swapped in a second call) is not here. It starts at [3 Grant Types](3_OAuth2-Grant-Types.md), then one note per flow: [4 Auth Code + PKCE](4_OAuth2-AuthCode-PKCE.md), [5 BFF](5_OAuth2-BFF-AuthCode-With-Secret.md), [6 Client Credentials](6_OAuth2-Client-Credentials.md).

---

## 5. Client ID and Client Secret

- **Neither is a token.** They are the **app's identity and password** towards the IdP.
- `client_id` = public name of the app. `client_secret` = its password.
- They are used only to **request** tokens. APIs never need them.

| Client type | Can keep a secret? | Example | Auth method |
|---|---|---|---|
| Confidential | Yes (server side) | SalesService, BFF | client_id + client_secret |
| Public | No (code visible to the user) | Angular SPA, mobile | client_id only + PKCE |

**"The UI's code is visible" means:** Angular is downloaded to the user's browser as plain JS files. Anyone can open DevTools or "View source" and read every value inside, including a `client_secret` if you put one there. So a secret in the UI is not a secret. SPAs are therefore public clients and use PKCE instead.

**Where each value lives, and whether you may log it:**

| Value | Secret? | Where it lives | Log it? |
|---|---|---|---|
| `client_id` | No, just a name | Angular config file (fine even in git). Server apps: appsettings. | Yes, useful for debugging ("which client asked for this token?") |
| `client_secret` | **Yes** | Server side only: appsettings for local dev, AWS Secrets Manager (or similar) in production. Never in Angular, never in git. | **Never** |
| Access / refresh token | Yes (bearer, usable by whoever holds it) | Memory of the Client | **No** |

Putting `client_id` in AWS Secrets Manager for the UI would add nothing: Angular is downloaded to the browser, so whatever it reads ends up visible anyway.

**What if a service sent only `client_id`?** Nothing proves it is the real service. `client_id` is public, so anyone who learns it (logs, config, a colleague) could request tokens with that service's permissions. The `client_secret` is the only proof of "I really am SalesService". Keycloak requires **Client authentication ON** for the Client Credentials grant for this reason. A browser flow can go without a secret because a human must still log in and PKCE protects the code step.

Apart from the token request, a service rarely uses `client_id`: the API call itself carries only the access token. The access token does contain the client id (`azp` claim in Keycloak, `client_id` in Cognito), so an API can optionally allow only certain callers.

"Can the client keep a secret?" means: can the **app that starts the login** (the Client, not the human) hold its own `client_secret` safely?

How do we know? **You decide from where the code runs.** Keycloak does not detect it:

| Where the code runs | Verdict | Keycloak setting |
|---|---|---|
| Your server, user cannot open it (SalesService, BFF) | Confidential | Client authentication **ON** |
| User's device (browser, phone). DevTools can read everything | Public | Client authentication **OFF** |

There are three different secrets in a login, do not mix them:

| Secret | Whose | Notes |
|---|---|---|
| User password | The human | Typed only on Keycloak's login page. The Client never sees it. |
| `client_secret` | The app | Generated by Keycloak when the client is registered. An admin copies it into the server-side config of the app. It is not returned during login. |
| PKCE `code_verifier` | One login attempt | Random value created by the app per login and thrown away. Takes the place of `client_secret` for public clients. |

Which standard defines what:

| Thing | Defined by |
|---|---|
| Flows, `client_id`, `client_secret`, scopes, access token | OAuth2 |
| ID token, `openid` scope, `/userinfo`, user claims | OIDC |
| Token format (header.payload.signature) | JWT |

```mermaid
flowchart LR
    JWT[JWT: format] --- OA[OAuth2: access]
    OA --- OIDC[OIDC: identity]
```

---

## 6. What must be registered at the IdP

Two different kinds of registration. Mixing them was the most common mistake.

| | Registered as a **client** | Declared as an **API / audience** |
|---|---|---|
| Purpose | Allowed to ask for tokens | Allowed to be the target (`aud`) of tokens |
| Gets | `client_id` (+ `client_secret` if confidential) | Audience identifier (for example `ec-api`) + scopes |
| Hotel | Staff badge to request keycards | Door that exists in the lock system |

The rule per app:

| App | Asks for tokens? | Receives tokens? | At the IdP |
|---|---|---|---|
| Angular | Yes | No | Client (public, PKCE) |
| SalesService | Yes | No | Client (confidential) |
| EC.Api / Gateway | Only if it calls other HTTP APIs | Yes | Audience + scopes. Also a client **only** if it asks for tokens |
| Console app using only RabbitMQ | No | No | Nothing. RabbitMQ has its own auth, not OAuth2 |

Receivers do **not** need a client ID. They need the **authority** (to get signing keys) and the expected **audience**. Neither is a secret.

`client_id` vs audience identifier:

| | client_id | audience (`aud`) |
|---|---|---|
| Identifies | The app that asks | The API that receives |
| Appears in | Token request | Token's `aud` claim |
| Example | `web-client` | `ec-api` |

---

## 7. IdP setup checklist (prerequisites before any token flows)

| # | Set up at Keycloak | Example in this repo |
|---|---|---|
| 1 | Realm (isolated tenant of users and apps) | `ecommerce` |
| 2 | Users and roles | roles `customer`, `admin` |
| 3 | APIs as audience + scopes | audience `ec-api`, scopes `case.read`, `case.write` |
| 4 | Clients | `web-client` (public, PKCE), `ec-service-client` (client credentials) |
| 5 | Client settings | redirect URIs, allowed origins, grant types |
| 6 | Token contents | `aud`, `scope`, roles claim mapped into the access token |

What each app is configured with:

| App | Configuration |
|---|---|
| Angular | authority, `client_id`, redirect URI |
| SalesService | authority, `client_id`, `client_secret` |
| EC.Api / Gateway | authority, audience |

- **Authority** = the IdP base URL. From it the app reads the discovery document and the **JWKS** (public signing keys), so APIs validate tokens **offline** with no call per request.
- `Authority` and `Audience` contain **no secret**.
- Production: IdP must run over **HTTPS**. Tokens in transit are bearer credentials.

Basic needs, in order (Phase 2 Step 1): run Keycloak over HTTPS, create realm, users and roles, declare the API and scopes, register the clients, configure the apps.

---

## 8. Terminology across IdPs

> From memory, verify exact names and URLs against vendor docs before relying on them.

| Concept | Keycloak | Cognito | Entra ID | Okta |
|---|---|---|---|---|
| Tenant | Realm | User pool | Tenant | Org |
| Client | Client | App client | App registration | Application |
| API / audience | Client scope + audience mapper | Resource server | Exposed API (App ID URI) | Authorization server audience |
| Scopes | Client scopes | Resource server scopes | Exposed API scopes | Authorization server scopes |

Cognito access tokens carry `client_id` and no `aud`, so audience validation differs there. Keeping the app IdP-agnostic (via `IClaimsTransformation`) protects against these differences.

---

## 9. Related things (names you will hear)

- **SAML**: older XML-based SSO, mostly enterprise and legacy.
- **JWT family**: JWS (signed, what we use), JWE (encrypted).
- **Extensions**: PKCE, token exchange, DPoP.
- **LDAP / AD / Kerberos**: directory and network auth, not web token flows. IdPs can sit in front of them.

---

## 10. Doubts cleared (quick checks)

| Doubt | Answer |
|---|---|
| Access token for UI, ID token for API? | Reversed. API gets the access token, UI keeps the ID token. |
| OAuth2 = authentication? | No. OAuth2 = authorization, OIDC = authentication. |
| Is client secret a token? | No, it is the app's password to request tokens. |
| Does the API need a client ID? | No. It needs authority + audience, and the IdP must know the API as an audience with scopes. |
| Does a console app need client ID and secret? | Only if it requests tokens for HTTP calls. RabbitMQ-only: no. |
| Does the API need no registration at all? | No client registration, but it must exist as an audience. |
| Opaque-token exception | Some IdPs issue opaque access tokens. Then the API calls the introspection endpoint instead of validating a JWT offline. |
| Role check: Akshay logs into Angular, Angular calls EC.Api with a Keycloak token | Akshay = Resource Owner, Angular = Client, Keycloak = Authorization Server, EC.Api = Resource Server |

---

## 11. Summary

- **OAuth2**: how an app gets permission to call an API.
- **OIDC**: how the app learns who the user is (adds the ID token).
- **JWT**: just the token format.

One-line interview answer: *OAuth2 is the authorization framework, OIDC adds authentication on top via the ID token, and JWT is the signed token format both commonly use, validated offline by APIs using the IdP's public keys.*
