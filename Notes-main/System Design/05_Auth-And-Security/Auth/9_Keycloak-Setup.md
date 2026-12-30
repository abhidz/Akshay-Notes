# 9. Keycloak Setup: What We Did and Why

Back to [0_Auth-RoadMap.md](0_Auth-RoadMap.md). Concepts: [2_OAuth2-vs-OIDC-vs-JWT.md](2_OAuth2-vs-OIDC-vs-JWT.md), [4_OAuth2-AuthCode-PKCE.md](4_OAuth2-AuthCode-PKCE.md).

Code lives in `AuthPoc/keycloak/`. Realm: `ecommerce`. Admin console: `http://localhost:8180` (`admin` / `admin`, sandbox only).

---

## 1. What Keycloak is

A server you run (like SQL Server or RabbitMQ), not a NuGet package. It is the Identity Provider: stores users and passwords, shows the login page, issues tokens.

| | What it is | Example |
|---|---|---|
| NuGet package | Library compiled into your app | `Microsoft.AspNetCore.Authentication.JwtBearer` |
| Docker service | Separate program in its own container | Keycloak, SQL Server, RabbitMQ |

Our API never sees passwords. It only checks the token. Hosted alternatives: Entra ID, Auth0, Okta.

---

## 2. Each setup item: why we need it

Hotel mapping: Keycloak = reception desk, token = key card.

| Setup item | Hotel meaning | Why we need it | What breaks without it |
|---|---|---|---|
| Container (`start-dev`, port 8180) | Reception desk opens | Something has to issue tokens | No login at all |
| Named volume `keycloak-data` | Your own locker, survives checkout | Keeps the realm after `docker compose down` | Realm lost on every `down` |
| Realm `ecommerce` | The hotel (own guest list, own rules) | Isolated space for our users and clients. `master` is only for managing Keycloak | Users would sit in the admin realm |
| Roles `customer`, `admin` | Badge type: guest or staff | API can answer "may this kind of person do this?" | Every logged-in user looks identical, API can only ask "logged in?" |
| Users `customer-akshay`, `admin-staff` | Sample guests | Nobody can log in without a user. Two users prove the API treats customer and admin differently (401 vs 403) | Nothing to test with |
| Client `web-client` | Guest list entry: "the Angular app may ask for key cards" | Keycloak only issues tokens to registered apps | Login request rejected |
| Scopes `case.read`, `case.write` | What the card allows the app to do | Limits what the app can do with the user's account | App gets all-or-nothing |
| Audience `ec-api` (scope `ec-api-audience`) | Which building the card opens | API can reject tokens meant for other services | Any valid token from this realm would work on every API |

---

## 3. Role vs scope vs audience

| Concept | Answers | Example |
|---|---|---|
| Role | What kind of person is this? | `customer` |
| Scope | What may this app do for the user? | `case.read` |
| Audience | Which service is this token for? | `ec-api` |

The API checks all three: valid signature, `aud` equals `ec-api`, right scope or role for the endpoint.

---

## 4. Client settings and why

`web-client` is a **public** client: Angular runs in the browser and cannot keep a secret.

| Setting | Value | Why |
|---|---|---|
| Client authentication | Off | Off = public, no `client_secret` |
| Standard flow | On | Authorization Code flow |
| Direct access grants | Off | Dead Password grant |
| Implicit flow | Off | Dead grant |
| Valid redirect URIs | `http://localhost:4200/*` | Only places Keycloak may return the `code` to |
| Web origins | `http://localhost:4200` | CORS for the browser calling the token endpoint |
| PKCE method (Advanced tab) | `S256` | Keycloak rejects logins that skip PKCE |

**Why Keycloak checks the redirect URI in advance:** otherwise an attacker sends a link with `redirect_uri=https://evil.com`, the victim logs in on the real page, and the `code` goes to the attacker.

**Why PKCE is the second defense:** the `code` travels in the redirect URL (front channel) and can leak. The `code_verifier` never travels there. Only the SHA256 hash (challenge) is sent at login start, and a hash cannot be reversed. The verifier goes once, in a direct POST to Keycloak's token endpoint (back channel). A thief with the `code` alone cannot redeem it.

---

## 5. Scope type: Default vs Optional

| Scope | Attached to `web-client` as | Why |
|---|---|---|
| `ec-api-audience` | Default | Every token must carry `aud: ec-api` |
| `case.read`, `case.write` | Optional | Angular must ask with `scope=openid case.read case.write`. Least privilege. Default would always grant them |

Audience goes in the access token only, not the ID token. The audience says who may accept the token, which is the API's concern. The ID token is for Angular to read and is never sent to the API.

---

## 6. Built-in client scopes: do not delete

Keycloak attaches these to `web-client` automatically as Default.

| Built-in scope | What it does for us |
|---|---|
| `basic` | Adds `sub` (user ID) |
| `roles` | Adds `realm_access.roles`, our role claim |
| `profile`, `email` | Name and email claims |
| `web-origins` | CORS (`allowed-origins`) |
| `acr` | Authentication-level claim |

Unused optional ones (`address`, `phone`, `microprofile-jwt`, `organization`) are safe to delete but pointless. Built-in roles `default-roles-ecommerce`, `offline_access`, `uma_authorization` stay: `offline_access` allows long-lived refresh tokens.

---

## 7. Setup item to token claim

```mermaid
flowchart LR
    R[Realm ecommerce] --> ISS["iss"]
    U[User + role customer] --> ROLES["realm_access.roles"]
    U --> SUB["sub"]
    C[Client web-client] --> AZP["azp"]
    S["Scopes case.read / case.write"] --> SCOPE["scope"]
    A["Scope ec-api-audience + Audience mapper"] --> AUD["aud: ec-api"]
    CR["Valid redirect URIs / Web origins"] --> AO["allowed-origins"]
```

Real token for `customer-akshay` (checked with Clients > web-client > Client scopes > Evaluate > Generated access token):

| Claim | Value | Comes from |
|---|---|---|
| `iss` | `http://localhost:8180/realms/ecommerce` | Realm |
| `aud` | `["ec-api", "account"]` | `ec-api-audience` mapper. `account` comes from built-in `audience resolve`, harmless. `aud` is an array, `AddJwtBearer` accepts if `ec-api` is one entry |
| `azp` | `web-client` | Client |
| `sub` | UUID | User. Later mapped to `Customer.ExternalIdentityId` |
| `realm_access.roles` | contains `customer` | Role mapping |
| `scope` | `openid case.read case.write profile email` | Scopes |
| `exp` minus `iat` | 300 s | Access token lifetime, which is why refresh tokens exist |

Two things to remember for the API:
- `scope` is one space-separated string, not an array.
- `realm_access.roles` is nested JSON, so ASP.NET does not read it as roles by default. That is why `IClaimsTransformation` (mapping to `ec_role`) is needed.

---

## 8. Who does this in a company

A platform, DevOps or identity team owns the IdP and automates it (Terraform Keycloak provider, Entra: Terraform `azuread` or Bicep, realm JSON import, `keycloak-config-cli`). Nobody configures production by hand, because it cannot be reviewed, repeated or rolled back.

Developer job: know what to request, for example "public client `web-client`, redirect URI, scopes `case.read` and `case.write`, audience `ec-api`", and consume it.

Four things reach your code:
1. Issuer (who signed the token)
2. Audience (who it is for)
3. Scopes and roles (what it allows)
4. Redirect URI (where login returns)

Our realm export JSON in `AuthPoc/keycloak/` will be our "Terraform". It is created at the end of folder 1.

---

## 9. Docker volume

| Command | Container | Volume (realm, users) |
|---|---|---|
| `docker compose stop` / `restart` | kept | kept |
| `docker compose down` | deleted | kept |
| `docker compose down -v` | deleted | deleted |

The volume is a folder Docker keeps on your PC, plugged into the container. The container is the hotel room that is cleaned at checkout, the volume is your locker.
