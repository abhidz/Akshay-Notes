# Auth Foundations: Why Authentication and Authorization Exist

Part of the OAuth2 / OIDC / JWT phase (see [0_Auth-RoadMap.md](0_Auth-RoadMap.md)). Next: [2_OAuth2-vs-OIDC-vs-JWT.md](2_OAuth2-vs-OIDC-vs-JWT.md).

## Problem today

```
Angular/Postman -> Gateway -> EC.Api -> DB
```

Anyone who can reach the URL can call `POST /Case`. Nothing answers:
- Who is calling? (identity)
- What are they allowed to do? (permission)
- Which customer's data can they see? (tenant / ownership)

"It's inside our network" (VPN, private subnet) is not identity.

## AuthN vs AuthZ

| Concept | Question | Example |
|---|---|---|
| Authentication (AuthN) | Who are you? | "I am akshay@nice.com" |
| Authorization (AuthZ) | What can you do? | "Akshay can read Cases, not delete Customers" |

AuthN comes first.
- `401 Unauthorized` = actually "unauthenticated" (I don't know who you are).
- `403 Forbidden` = I know who you are, you are not allowed.

## Naive approach and why it fails

Every service builds its own login (user table, password hashing, sessions). With Api, Onboarding, Sales, Screening, Notification:

1. Duplicated credential storage: every service holds password hashes, so the breach surface is multiplied.
2. No SSO: the user logs in separately per app.
3. Hard to get right: MFA, reset, lockout, brute force protection.
4. Compliance (SOC2/ISO): auditors want one place that proves how identity works.

## Standard solution: centralize identity

```mermaid
flowchart LR
    U[User / Client App] -->|1. login| IdP[Identity Provider<br/>Keycloak / Entra / Okta / Cognito]
    IdP -->|2. signed token| U
    U -->|3. call API + token| GW[Gateway]
    GW --> API[EC.Api]
    API -. verify signature only .-> IdP
```

One service (the IdP) authenticates. Everyone else only verifies a token the IdP issued. APIs never see a password (delegated authentication).

Our plan uses Keycloak, kept IdP-agnostic so swapping to Entra/Okta/Cognito is configuration.

## Token vs session

- **Session (cookie + server memory)**: server stores "session 123 = Akshay", looked up on every request. Needs sticky sessions or a shared store (Redis) when scaled.
- **Token (self-contained, signed)**: carries "I'm Akshay, role=Admin, expires 10:30", signed by the IdP. Any API instance verifies it locally with the IdP's public key. No DB or network call. Stateless, scales horizontally.

Trade-off: a token cannot be revoked before expiry (no server state to delete). Fix = short lifetimes (5 to 15 min) plus refresh tokens.

## Q&A

**Q1. `ec-api` runs x3 behind nginx. Why do server-side sessions hurt, why not JWTs?**
- Session state lives in one instance's memory, so the other instances don't know about it.
- Sticky sessions are a workaround, not the fix: lost on restart or scale-down, uneven load. The other fix is a shared store (Redis), which adds a network hop per request.
- JWT carries identity itself; every instance verifies it locally. No shared state.

**Q2. User is fired at 10:00, token expires 10:15. What does he still have, and what are the mitigations?**
**What he still has**
- Access until 10:15. The API only checks the token's signature and expiry, never asks the IdP "is he still employed?", so a valid JWT can't be cancelled early.

**Role of the refresh token**
- The refresh token is a long-lived token the client sends to the IdP to get a new access token when the old one expires.
- At 10:15 the IdP decides:
  - User disabled at the IdP: refresh fails, session ends at 10:15.
  - User still active at the IdP (HR fired him but nobody told the IdP): refresh succeeds, he stays in indefinitely.
- So the refresh token does not protect you. It only works because the IdP can refuse it. Auto-refresh by the client is normal and correct.

**Mitigations (ways to limit the damage)**
1. Short access-token lifetime (5 to 15 min). Shrinks the leftover window, does not remove it.
2. Disable the user and revoke their sessions/refresh tokens at the IdP, in the same step as the firing. This is the main fix: the next refresh fails. In real companies, automate it (HR system -> IdP via SCIM/directory sync), because manual offboarding is how users stay active by mistake.
3. High-risk operations (payments, admin): check on every request, using either token introspection (ask the IdP "is this token still active?") or a deny-list in Redis. This cuts access immediately but costs a lookup, giving up some statelessness.

## Defense in depth (preview)

```
Client -> Gateway (validates token, coarse check) -> EC.Api (validates again + fine-grained policies)
```

The gateway rejects junk early, but each service still validates. "Trust the gateway" fails the day someone calls a service directly.
