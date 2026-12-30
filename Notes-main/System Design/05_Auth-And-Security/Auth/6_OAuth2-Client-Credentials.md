# 6. Client Credentials (service to service, no human)

> Overview: [3 Grant Types](3_OAuth2-Grant-Types.md) | Words: [2, section 2a](2_OAuth2-vs-OIDC-vs-JWT.md)

Used when there is **no human**: SalesService calls EC.Api, a job runs at night. The Client is **confidential**.

---

## 1. What it is

- "Client credentials" = `client_id` + `client_secret` = username + password for a **program**.
- The **Client Credentials grant** = the procedure that uses that pair to get a token. The pair **is** the whole login.
- Hotel view: staff show their own badge at reception and get a service card. No guest involved.

Sample values (made up): `SECRET-1` = `client_secret`, `AT-1` = access token.

```mermaid
sequenceDiagram
    autonumber
    participant S as SalesService (Client, confidential)
    participant K as Keycloak
    participant A as EC.Api (Resource Server)
    S->>K: client_id (sales-service) + client_secret (SECRET-1), grant_type client_credentials
    K->>K: does SECRET-1 match the one registered for sales-service?
    K-->>S: access token only (AT-1), subject = the service, no ID token
    S->>A: Authorization: Bearer AT-1
    A->>A: validate signature, iss, aud, exp (offline)
    A-->>S: data
    Note over S,K: When AT-1 expires, SalesService simply asks again (repeat step 1)
```

- Sent **once** to Keycloak. The API only ever sees the access token, never the `client_secret`.
- No ID token: there is no human to identify. This is plain OAuth2, no OIDC.
- The token's subject is the **service**, not a user.

---

## 2. Who calls the IdP, and when

**Correction to a common picture:** `client_id` + `client_secret` are **not** sent on every API call. They go to the IdP **only to get a token**, and the token is then reused until it is about to expire.

| Who | When | What it sends | To whom |
|---|---|---|---|
| The **calling service itself** (SalesService), in its own code | Only when it has no valid token: first call, then again shortly before expiry (a token lives about 5 to 60 minutes) | `client_id` + `client_secret` + `grant_type=client_credentials` | The IdP's token endpoint |
| The same service | On **every** call to the API | `Authorization: Bearer <token>` only | EC.Api |

- Nobody else makes the token call: not the API, not the user, not the IdP on its own. The service that needs the token asks for it.
- Typical shape in code: a **token provider** (asks the IdP, caches the token, renews it before expiry) plus a small **handler** on the HTTP client that attaches the cached token to each outgoing request. The business code just calls `GET /cases` and never touches a token. Real implementation: [3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md](3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md).
- There is **no refresh token** in this grant. "Refreshing" means asking the IdP again with the secret.
- With 1000 calls in 5 minutes, the IdP sees **1** token request. The API sees 1000 Bearer calls.

**Does the token expire? Yes, and the calls keep working.** No refresh token does not mean no expiry. The access token always has an `exp` (for example 300 s). The service just replaces it by asking again:

```mermaid
sequenceDiagram
    autonumber
    participant S as SalesService (token provider + handler)
    participant K as IdP
    participant A as EC.Api
    S->>K: no token yet: client_id + client_secret
    K-->>S: AT-1 (expires in 300 s)
    S->>A: call with AT-1 (200 OK), repeated many times
    Note over S: about 270 s: AT-1 is close to expiry, so the provider treats it as expired early
    S->>K: ask again: client_id + client_secret
    K-->>S: AT-2 (expires in 300 s)
    S->>A: next call with AT-2 (200 OK)
```

- The provider renews the token **slightly before** it expires (a safety margin of about 30 s), so a request is never sent with a token that dies in flight.
- If an expired token still reaches the API (clock drift, a bug), the API answers **401**. The service should then fetch a new token once and retry.
- The user and the business code notice nothing.

**Can you see the "ask again" call in logs (Grafana and similar)?** Yes, the **fact** of it, never the secret:

| Where | What you see |
|---|---|
| The service's own log (shipped to Grafana/Loki, ELK, CloudWatch) | A line you write in the token provider, for example `Fetched new service token, client_id=sales-service, expires in 300s`. One line per renewal, roughly every 270 s. |
| The IdP's event or audit log | A client-login event with `client_id`, time, source IP and success or failure. Also the place to see wrong-secret attempts. |
| Metrics (Grafana dashboards) | A counter of token fetches and a counter of token-call failures. A flat fetch count with growing API 401s means renewal is broken. |

Keep it safe: log only `client_id`, result and `expires_in`. Never log the secret or the token, and be careful with tools that capture full HTTP request bodies (verbose HTTP logging, tracing agents, proxies like Fiddler), because the token request body **contains the secret**.

---

## 3. Where the credentials come from (created once, at the IdP)

Before any code runs, an admin **registers the calling service at the IdP**. Think of it as **issuing a staff badge to a new employee**:

| Hotel / office analogy | At the IdP |
|---|---|
| HR registers the new employee in the system | Admin creates a **client** (a registration entry for the app) |
| The badge number printed on the badge, not secret, anyone can read it | `client_id` (you can choose the name, for example `sales-service`) |
| A PIN that only the employee knows, handed over once | `client_secret`, **generated by the IdP at registration** and shown to the admin |
| HR decides what the badge opens (stores only, not vault) | Scopes / permissions the client may request |
| "This badge belongs to a staff member, not a guest" | The switch that says this client logs in **as itself, with no user** |

**About the checkbox you remember:** it works the opposite way round from "making the registration public".

| Setting (name differs per IdP) | ON | OFF |
|---|---|---|
| "Client authentication" / "confidential client" | The IdP **generates a secret**. For servers that can keep it safe. Needed for Client Credentials. | No secret. A **public** client (browser or mobile), which uses PKCE instead. |

Most IdPs also need the client to be allowed to log in **as itself** (a machine-to-machine / service-account option), and the allowed scopes set. The names vary (an "app client with a secret" in some, an "app registration with a client secret or certificate" in others, an "API services app" in others) but the three ideas are the same: register the client, get `client_id` + `client_secret`, allow it to act as itself with certain scopes.

Steps in order:

1. Admin registers the service as a client and turns confidential / client authentication **ON**.
2. IdP generates the secret. The admin copies it **once** (it can be rotated later).
3. Admin allows the service to act as itself and picks its scopes.
4. Admin hands `client_id` + `client_secret` to the team that deploys the service, through a secure channel (not chat or email).

---

## 4. Where the service keeps them

The service reads them from **configuration at startup**. The secret must never sit in source code or git.

| Value | Local development | Production |
|---|---|---|
| IdP address (authority / token endpoint) | appsettings | appsettings or environment variable |
| `client_id` | appsettings | appsettings or environment variable (not secret) |
| `client_secret` | A file that is **git-ignored** (for example `appsettings.Development.json`) or user-secrets | **A secrets manager** (AWS Secrets Manager, Azure Key Vault and similar), injected as an environment variable or read at startup |

- Only the config section the token provider reads matters: the code asks configuration for `ClientSecret` and does not care where it came from.
- If the secret is missing or wrong in an environment, the **token call fails with 401** (it never reaches the API). That is the first thing to check when a service works locally but not in production.
- Rotating a secret = generate a new one at the IdP, update the secrets manager, restart or reload the service.
- Never log the secret or the token. Logging `client_id` is fine.

---

## 5. Why the secret is mandatory here

There is no human and no browser, so there is no login and no PKCE. The `client_secret` is the **only** proof of "I really am SalesService".

- `client_id` is public, just a name. If a service sent only `client_id`, anyone who learned it (logs, config, a colleague) could request tokens with that service's permissions.
- So Keycloak requires **Client authentication ON** for this grant.
- Store the secret server side only (appsettings locally, AWS Secrets Manager or similar in production). Log `client_id` if useful, **never** the secret or the access token. See [2, section 5](2_OAuth2-vs-OIDC-vs-JWT.md).
- Apart from the token request, a service rarely uses `client_id`: the call to the API carries only the access token.

---

## 6. Acting for a user

Client Credentials gives the service's **own** identity. If the call must carry a user's identity, the service forwards or exchanges that user's token instead.
