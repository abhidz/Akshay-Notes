# 7. Refresh Token (keep the session alive without logging in again)

> Overview: [3 Grant Types](3_OAuth2-Grant-Types.md) | Comes from: [4 Auth Code + PKCE](4_OAuth2-AuthCode-PKCE.md)

---

## 1. Why it exists

- The access token is **short-lived** (for example 5 to 15 minutes), so a stolen one is useful only briefly.
- Without more, the user would log in again every 15 minutes.
- The **refresh token** is a long-lived voucher (hours or days). The Client sends it to Keycloak to get a new access token **without the user typing anything**.

Hotel view: the keycard works for 15 minutes. The renewal voucher lets you get a fresh card at reception without a new passport check.

| | Access token | Refresh token |
|---|---|---|
| Lifetime | Minutes | Hours or days |
| Sent to | The API (Bearer) | **Keycloak only** |
| If stolen | Short damage window | Long damage window, worth more to a thief |

The refresh call returns a **new access token and a new refresh token** (rotation, section 3). The ID token is a third token but Angular keeps it for itself and never sends it anywhere.

---

## 2. Flow

Sample values (made up): `AT-1` / `RT-1` = the tokens from login, `AT-2` / `RT-2` = the new pair after refresh.

```mermaid
sequenceDiagram
    autonumber
    participant A as Angular
    participant K as Keycloak
    participant G as Gateway / EC.Api
    A->>G: call with access token (AT-1)
    G-->>A: 401 (AT-1 expired)
    A->>K: refresh token (RT-1) + client_id (web-client), no client_secret for public
    K->>K: RT-1 valid and not used before? yes, mark RT-1 as used
    K-->>A: NEW access token (AT-2) + NEW refresh token (RT-2)
    A->>G: same call with new access token (AT-2)
    G-->>A: 200 data
```

The user sees nothing. The API never sees the refresh token.

In this flow Angular waits for a 401 and then refreshes. Many Angular libraries refresh a little **before** expiry instead, so the user never sees a failed call.

---

## 3. Protecting it: rotation

- **Rotation:** each refresh token works **once**. Every refresh returns a new refresh token and the old one dies.
- **Reuse detection:** if an old refresh token is used again, someone copied it. Keycloak revokes the whole chain and the user must log in again.
- Idle and maximum session lifetimes at Keycloak cap how long a refresh chain can live.

---

## 4. What refresh does not do

- It is **not** a revocation tool. If a user is fired and disabled at Keycloak, the next refresh fails, but the current access token stays valid until it expires. That is why access tokens are short.
- Where Angular stores it (memory vs `localStorage`) is a trade-off. `localStorage` is exposed to XSS. A BFF ([5](5_OAuth2-BFF-AuthCode-With-Secret.md)) keeps it on the server.

---

## 5. Doubts cleared

| Doubt | Answer |
|---|---|
| API returns 401 because the access token expired. Which token does Angular send, and to whom? | The **refresh token**, to **Keycloak** (the auth server), not to the API. |
| So there are two tokens: bearer (short life) and refresh, which gets a new pair? | Yes. Access token = bearer token (sent to the API, lives minutes). Refresh token (sent to Keycloak only, lives hours or days). A refresh returns a new access token plus a new refresh token. |
| Why is a refresh token more dangerous to lose than an access token? | Stolen access token: the thief can call the API for about 15 minutes. Stolen refresh token: the thief can keep minting new access tokens for days. They hold the keycard machine, not one keycard. Rotation and reuse detection limit this. |
