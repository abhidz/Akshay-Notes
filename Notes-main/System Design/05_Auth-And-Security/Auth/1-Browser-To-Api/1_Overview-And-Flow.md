# 1. Browser to API: Overview and Flow

Back to [../0_Auth-RoadMap.md](../0_Auth-RoadMap.md). Concepts: [../4_OAuth2-AuthCode-PKCE.md](../4_OAuth2-AuthCode-PKCE.md). Keycloak setup: [../9_Keycloak-Setup.md](../9_Keycloak-Setup.md).

Code: [AuthPoc/1-Browser-To-Api/](../../../../../AuthPoc/1-Browser-To-Api/). Two projects: `Demo.Api` (.NET 10) and `web-app` (Angular 19).

---

## 1. What we built

Angular logs the user in at Keycloak (Authorization Code + PKCE), keeps the tokens, attaches the access token to every API call, and `Demo.Api` validates it and decides who may do what.

| Step | What | Why | Note |
|---|---|---|---|
| 1 | `Demo.Api` validates the JWT | API must trust only tokens issued by our Keycloak for `ec-api` | [2_Demo-Api-JWT-Validation.md](2_Demo-Api-JWT-Validation.md) |
| 2 | Angular login with Code + PKCE | Real login flow, no password in our app | [3_Angular-Login-PKCE.md](3_Angular-Login-PKCE.md) |
| 3 | Scope and role policies | "Logged in" is not "allowed": 401 vs 403 | [4_Authorization-401-vs-403.md](4_Authorization-401-vs-403.md) |
| 4 | Refresh token and silent renew | Access token lives 5 minutes, user must not be logged out | [5_Token-Expiry-And-Refresh.md](5_Token-Expiry-And-Refresh.md) |
| 5 | `case.write` scope and per-case ownership | Scopes and roles say what a caller may do, not whether this record is theirs | [6_Case-Write-And-Ownership.md](6_Case-Write-And-Ownership.md) |

---

## 2. End-to-end flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Angular (localhost:4200)
    participant K as Keycloak (localhost:8180)
    participant API as Demo.Api (localhost:5169)

    U->>A: Click Login
    A->>K: /auth?response_type=code&code_challenge=...&scope=openid case.read case.write
    K->>U: Login page
    U->>K: customer-akshay / password
    K->>A: Redirect to :4200/?code=...&state=...
    A->>K: POST /token (code + code_verifier)
    K->>A: access_token + id_token + refresh_token
    A->>API: GET /whoami (Authorization: Bearer access_token)
    API->>API: Validate signature, iss, aud, exp (cached Keycloak public keys)
    API->>A: 200 + claims
```

Password goes only to Keycloak. The API never sees it.

---

## 3. Ports and URLs

| Piece | URL | Where it is set |
|---|---|---|
| Keycloak | `http://localhost:8180` | `AuthPoc/keycloak/docker-compose.yml` |
| Demo.Api | `http://localhost:5169` (`http` launch profile) | `Properties/launchSettings.json` |
| Angular | `http://localhost:4200` | [angular.json](../../../../../AuthPoc/1-Browser-To-Api/web-app/web-app/angular.json#L80) |

Angular must run on `localhost:4200` because Keycloak's redirect URI and web origin for `web-client` are exactly `http://localhost:4200`.

---

## 4. Test matrix (what we verified)

| User | `/whoami` | `/cases` (scope `case.read`) | `/admin/ping` (role `admin`) |
|---|---|---|---|
| `customer-akshay` | 200 | 200 | 403 |
| `admin-staff` | 200 | 200 | 200 |
| No token or expired token | 401 | 401 | 401 |

Expired token (401) was shown first, then fixed with refresh ([note 5](5_Token-Expiry-And-Refresh.md)).

The `/cases` row above is from the first version (a stub). Later `/cases` became a real per-user endpoint with `POST /cases` and an ownership check. Its own test matrix (akshay, bob, admin) is in [note 6](6_Case-Write-And-Ownership.md#7-test-setup-and-results).

---

## 5. Not done yet in this folder

- Logout test (button exists, not verified), parked
- Realm export (`--import-realm`) so Keycloak setup is reproducible, parked
- Refresh token rotation and reuse detection (not tested)
