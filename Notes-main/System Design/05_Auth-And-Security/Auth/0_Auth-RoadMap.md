# Auth Roadmap (OAuth2 / OIDC / JWT)

Main roadmap row: [0_RoadMapLearning.md](../../00_Roadmap/0_RoadMapLearning.md) row 20. IdP: Keycloak. UI: Angular.

---

## Part A: Concepts (learning)

| # | Topic | Note | Status |
|---|---|---|---|
| 1 | Why AuthN / AuthZ, tokens vs sessions | [1_Why-AuthN-AuthZ.md](1_Why-AuthN-AuthZ.md) | ✅ Done |
| 2 | OAuth2 vs OIDC vs JWT, four roles, client ID/secret, IdP setup checklist, vocabulary cheat sheet | [2_OAuth2-vs-OIDC-vs-JWT.md](2_OAuth2-vs-OIDC-vs-JWT.md) | ✅ Done |
| 3 | Grant types overview, dead grants, decision rule | [3_OAuth2-Grant-Types.md](3_OAuth2-Grant-Types.md) | ✅ Done |
| 4 | Authorization Code + PKCE (Angular / mobile) | [4_OAuth2-AuthCode-PKCE.md](4_OAuth2-AuthCode-PKCE.md) | ✅ Done |
| 5 | BFF + Authorization Code with `client_secret` | [5_OAuth2-BFF-AuthCode-With-Secret.md](5_OAuth2-BFF-AuthCode-With-Secret.md) | ✅ Done |
| 6 | Client Credentials (service to service) | [6_OAuth2-Client-Credentials.md](6_OAuth2-Client-Credentials.md) | ✅ Done |
| 7 | Refresh token, rotation, reuse detection | [7_OAuth2-Refresh-Token.md](7_OAuth2-Refresh-Token.md) | ✅ Done |

Reference: [8_Implementation-Plan.md](8_Implementation-Plan.md) (decisions, UI-to-API vs Gateway vs BFF, IdP differences).

Implementation notes: [9_Keycloak-Setup.md](9_Keycloak-Setup.md) (what we set up in Keycloak and why, each item mapped to the token).

Implementation notes, folder 1: [1-Browser-To-Api/](1-Browser-To-Api/1_Overview-And-Flow.md) (JWT validation, Angular PKCE login, 401 vs 403 policies, refresh token, case.write and ownership).

---

## Part B: Implementation

### B1. Sandbox: `AuthPoc/` (auth-only code, one folder per approach)

Folder structure created. Order: shared Keycloak, then 1, then 3, then 2 (simple to hard).

| # | Step | Outcome | Status |
|---|---|---|---|
| 1 | `AuthPoc/keycloak/` | Compose + realm `ecommerce`, roles `customer` / `admin`, test users `customer-akshay` / `admin-staff`, client `web-client` (public, PKCE `S256`), scopes `case.read` / `case.write`, audience `ec-api` (verified with Evaluate). See [9_Keycloak-Setup.md](9_Keycloak-Setup.md) | ✅ Done |
| 2 | `AuthPoc/1-Browser-To-Api/` | Demo.Api `AddJwtBearer` (authority + audience), `[Authorize]`, scope/role policies, Angular Code + PKCE, interceptor, 401 handling, `case.write` scope, per-case ownership (resource-based handler). Notes: [1-Browser-To-Api/](1-Browser-To-Api/1_Overview-And-Flow.md), [6_Case-Write-And-Ownership.md](1-Browser-To-Api/6_Case-Write-And-Ownership.md) | ✅ Done (JWT, login, interceptor, policies, ownership: akshay 200, bob 403, admin 200) |
| 3 | `AuthPoc/3-Api-To-Api/` | Worker with Client Credentials, token cache, `DelegatingHandler`. Notes: [3-Api-To-Api/](3-Api-To-Api/1_Overview-And-Setup.md) | ✅ Done (200 on `/cases`, 403 on `/admin/ping`) |
| 4 | `AuthPoc/1-Browser-To-Api/` (extend) | Refresh token: silent refresh, then rotation and reuse detection. Notes: [5_Token-Expiry-And-Refresh.md](1-Browser-To-Api/5_Token-Expiry-And-Refresh.md) (test steps in section 4) | 🟡 Silent refresh working. **Only remaining item:** run the rotation and reuse detection test (about 20 minutes) |
| 5 | `AuthPoc/2-Browser-Bff-Api/` | OIDC cookie login, server-side tokens, YARP forwards bearer. Notes: [2-Browser-Bff-Api/](2-Browser-Bff-Api/1_Concept-And-Flow.md), [2_Boilerplate-3-Apps-YARP.md](2-Browser-Bff-Api/2_Boilerplate-3-Apps-YARP.md), [3_Login-Token-Forwarding-Csrf-Refresh.md](2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md) | ✅ Done (cookie login, bearer forwarding, Demo.Api JWT: 200 / 401 / 403 tested) |

**Stopping rule:** a topic is done when it can be explained and has been seen working once. Everything else in auth is out of scope. After step 4 is tested, mark row 20 in [0_RoadMapLearning.md](../../00_Roadmap/0_RoadMapLearning.md) done.
