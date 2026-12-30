# Phase 2: OAuth2 / OIDC / JWT Auth - Implementation Plan

Status: planned, not started. Implement one step at a time.

## Decisions

- Auth server: **Keycloak** in docker-compose (imported realm). Free, local, standards-compliant OIDC.
- Stay IdP-agnostic: one claims-normalization class (`IClaimsTransformation`) maps IdP claims to internal claims (`ec_role`, `ec_scope`, `ec_user_id`, `ec_tenant`). No Keycloak-specific packages or admin APIs in app code.
- Switching to Entra ID / Cognito later = config (authority, audience, scope names, client ids) + the one claims class + IdP-side setup.
- UI: **Angular**.
  - Phase A: Angular -> Gateway -> API (Code + PKCE, tokens in the browser).
  - Phase B: Angular -> separate `EC.Bff` (cookie) -> Gateway -> API.
- Link `Customer` to the IdP through `ExternalIdentityId`, not the raw `sub`.

## UI to API vs UI to Gateway vs UI to BFF

| | UI to API | UI to Gateway | UI to BFF |
|---|---|---|---|
| Login (Code + PKCE) done by | Angular (public client) | Angular (public client) | BFF (confidential client) |
| Tokens live | Browser memory | Browser memory | Server only |
| Browser sends | `Authorization: Bearer` | `Authorization: Bearer` | HttpOnly SameSite cookie |
| JWT validated by | API | Gateway, then services | Gateway and APIs (BFF attaches token) |
| Refresh | Browser | Browser | Server |
| Main risk | XSS steals token | XSS steals token | CSRF |

Chain in production: `Angular -> BFF -> Gateway -> APIs`. Gateway is client-agnostic; BFF is UI-specific session owner.

## Steps

| # | Step | Outcome |
|---|---|---|
| 1 | Keycloak in compose | Realm `ecommerce`, clients (`web-client` public/PKCE, `ec-service-client` client credentials), roles (`customer`, `admin`), scopes, test users |
| 2 | JWT validation in EC.Api | `AddJwtBearer` with authority + audience, `[Authorize]` on Case endpoints |
| 3 | Policies | Scope-based, role-based, owner-based (`IAuthorizationHandler`) |
| 4 | Gateway auth | JWT + audience check at Gateway, CORS, token forwarded downstream |
| 5 | API to API | Client credentials, token cache, `DelegatingHandler` |
| 6 | Angular app (Phase A) | Code + PKCE, interceptor, 401 handling, logout |
| 7 | Refresh token | Rotation, reuse detection, silent refresh |
| 8 | BFF (Phase B) | OIDC cookie login, server-side tokens, YARP forwards bearer, CSRF, Angular cookie-only |
| 9 | Multi-tenancy | `tenant_id` claim, `TenantId` on entities, EF Core global query filter, isolation tests |
| 10 | RabbitMQ auth | Per-service broker user + vhost permissions, TLS, `sub`/`tenant` in message headers, MassTransit filters restore context in consumers |

## Cross-cutting

- Secrets in env vars / vault, never appsettings.
- Log `sub` + correlation id in Serilog; log auth failures.
- Access token short-lived (5-15 min); refresh token rotation on.
- Consumers do not validate JWTs: queue is a trust boundary, security = broker credentials + propagated context headers.
- Out of scope initially: sociLaughal login, MFA (delegated to IdP).
- End of topic: write the real topic note from what was actually discussed/implemented and mark the roadmap row done.

## IdP differences to remember (Keycloak vs Entra ID)

| Concept | Keycloak | Entra ID |
|---|---|---|
| Authority | `.../realms/ecommerce` | `https://login.microsoftonline.com/{tenant}/v2.0` |
| Roles | `realm_access.roles` | `roles` (app roles) |
| Scopes | `scope` | `scp` (user tokens) |
| Stable user id | `sub` | `oid` (`sub` differs per app) |
| Client credentials | any scope | `.default` scope, app roles only |
| Audience | `ec-api` (audience mapper) | `api://<app-id>` |

Cognito: access token has no `aud` (uses `client_id`); groups in `cognito:groups`.
