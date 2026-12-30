# 4. Authorization Code + PKCE (Angular / mobile to API)

> Overview: [3 Grant Types](3_OAuth2-Grant-Types.md) | Related: [5 BFF](5_OAuth2-BFF-AuthCode-With-Secret.md), [7 Refresh Token](7_OAuth2-Refresh-Token.md)

Used when there is a **human** and the Client is **public** (cannot keep a `client_secret`): Angular SPA, mobile app. This is Phase A in our plan.

---

## 1. What is PKCE

PKCE = **Proof Key for Code Exchange** (pronounced "pixy").

Problem: a public client has no `client_secret`. The code returns through a browser redirect (URL), so a rogue extension or app could steal it and swap it for tokens. A confidential client is safe because a thief lacks the `client_secret`. PKCE gives a public client a throwaway secret **per login**.

Hotel view: the guest leaves only the fingerprint (hash) of a secret word at reception. Reception sends a claim ticket (code). To get the keycard the guest must say the secret word, and reception compares its hash to the fingerprint. A thief with only the ticket does not know the word.

| Term | Meaning |
|---|---|
| `code_verifier` | Random secret made fresh per login **attempt** (not per browser session), thrown away after the token call. Sent only in the last (back channel) call. |
| `code_challenge` | `SHA256(code_verifier)`. Safe to expose, a hash cannot be reversed. |
| `state` | Random value Angular sends and checks on return, so it only accepts responses to its own request. |
| `redirect_uri` | Where Keycloak sends the user back. Must exactly match the one registered for the client. |

The verifier is created fresh every login and discarded, so there is nothing permanent to leak. That is why PKCE works for public clients.

---

## 2. Step by step

The values in brackets are **made-up samples** so you can follow one value from where it is created to where it is used. Real values are long random strings.

| Sample | Stands for |
|---|---|
| `ABC` | `code_verifier` |
| `XYZ` | `code_challenge` = hash(`ABC`) |
| `CODE-1` | one-time authorization code |
| `AT-1` / `IDT-1` / `RT-1` | access token / ID token / refresh token |

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as Angular (public Client)
    participant K as Keycloak
    participant G as Gateway / EC.Api
    rect rgb(230, 240, 255)
    Note over A,K: AUTH PROCESS (only with Keycloak)
    U->>A: open the app
    A->>A: create code_verifier (ABC), then code_challenge = hash(ABC) = XYZ
    A->>K: redirect browser: client_id (web-client), redirect_uri, scope, state, code_challenge (XYZ)
    Note over K: Keycloak remembers XYZ for this login
    K->>U: show login page
    U->>K: username + password (+ MFA), typed only on Keycloak
    K->>A: redirect back with ?code=CODE-1&state=...
    A->>K: direct POST: code (CODE-1) + code_verifier (ABC), no client_secret
    K->>K: hash(ABC) = XYZ, equals the stored code_challenge (XYZ)? yes
    K-->>A: access token (AT-1) + ID token (IDT-1) + refresh token (RT-1)
    A->>A: read ID token (IDT-1), show "Hello Akshay"
    end
    rect rgb(230, 255, 235)
    Note over A,G: NORMAL API CALLS (no Keycloak, no code, no verifier)
    A->>G: POST /Case (create case) with Authorization: Bearer AT-1
    G->>G: validate signature, iss, aud, exp (offline)
    G-->>A: 201 Created
    A->>G: GET /Case/1 with Authorization: Bearer AT-1
    G-->>A: 200 data
    end
```

- **Front channel** (the two redirects): through the browser URL, visible to anyone. Only `XYZ` and `CODE-1` travel here, both useless alone.
- **Back channel** (the token POST): direct call Angular to Keycloak. `ABC` travels only here.
- A stolen code is useless without the verifier, and the verifier cannot be derived from the challenge.

---

## 3. What is sent where (login is separate from API calls)

| When | Call goes to | Sends | Gets back |
|---|---|---|---|
| Before login | nobody | Angular only generates `code_verifier` and `code_challenge` (and `state`) | nothing |
| Login redirect | Keycloak login page | `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge` | Login page. User types username and password **here**. |
| After login | Angular (redirect) | n/a | `code` + `state` in the URL |
| **Token call (once)** | **Keycloak token endpoint** | `code` + `code_verifier` + `client_id` + `redirect_uri` | access token, ID token, refresh token |
| Every API call (create case, get case) | Gateway / EC.Api | `Authorization: Bearer <access token>` | data |

- `code`: random opaque one-time string, valid for about a minute, used once. No meaning inside.
- `state`: not new data. Angular sent it and Keycloak just echoes it back. Angular compares it with its own copy.
- `code_verifier`: Angular made it itself. Keycloak never returns it.
- After the token call, `code`, `state` and `code_verifier` are thrown away. API calls carry only the access token.
- In the first call Angular sends the **hash** (`XYZ`). In the token call it sends the **real value** (`ABC`, not hashed). Keycloak hashes `ABC` itself and compares.

---

## 4. Why two calls, not one? (why Implicit was dropped)

**Question:** after login, why does Keycloak return a one-time code and make the app do a second call for the token? Why not return the access token straight away?

**Answer:** returning the token straight away is exactly the old **Implicit flow**, which is deprecated. The difference is the **channel**, not the number of calls.

**The problem:** the login redirect travels through the **URL**. In Implicit it would look like `https://app/callback?token=AT-1`, and a URL leaks in many places:

- browser history
- server and proxy logs
- the Referer header sent to other sites
- browser extensions
- on mobile, a malicious app registered for the same redirect scheme

A bearer token is usable by **whoever holds it, with no extra proof**, until it expires. So a token in a URL is a token anyone who sees that URL can use.

| | Call 1: login redirect (front channel) | Call 2: token request (back channel) |
|---|---|---|
| How | Browser **navigates** to a URL | App's JS sends a background `POST` over HTTPS |
| Data travels in | The URL (`?code=CODE-1`) | Request and response **body** |
| In browser history? | Yes (it is a page visit) | No (not a page visit) |
| In logs, Referer header, address bar? | Yes | No (bodies are not part of the URL) |
| Carries | Only the throwaway `CODE-1` | `CODE-1` + `ABC`, returns `AT-1` + `IDT-1` + `RT-1` |

**Intention:** keep the real tokens out of anything that can be seen as a URL.

**Implementation:**

1. Call 1 sends only the **hash** (`XYZ`) of the secret. The URL shows `XYZ` and `CODE-1`, never `ABC`.
2. Call 2 sends the real `ABC` in the POST body over TLS. Keycloak hashes it, compares it to the stored `XYZ`, and only then returns the tokens in the response body.

**What a hacker gets:**

| Flow | Attacker sees the redirect URL and gets | Can use it? |
|---|---|---|
| Implicit (token in URL) | The access token | **Yes, immediately** |
| Code + PKCE | `CODE-1` only | **No**, needs `ABC`, which is in no URL. The code is also one-time and expires in about a minute. |

| Attacker has | Result |
|---|---|
| Only `CODE-1` (stolen from the URL) | Cannot finish: no `ABC`, Keycloak rejects it |
| Only `ABC` | Useless: no code to exchange |
| Both, but late | Code is one-time and short-lived, and `ABC` is thrown away after the exchange |

**Is the hacker totally blocked? No, only the passive ones.**

- Everything above is a place where an observer can **look** (URLs, history, logs, Referer). PKCE shuts those down: the observer gets `CODE-1` and `XYZ`, never `ABC` or a token.
- To get tokens now, an attacker must break the TLS connection or read the app's memory. That is much harder than reading a URL.
- **Limit:** a compromised page (XSS) can read `ABC` and the tokens from memory. PKCE does not stop that, and nothing in OAuth does. That is a separate defence (CSP, input sanitising), and one reason the BFF pattern exists ([5](5_OAuth2-BFF-AuthCode-With-Secret.md): tokens never reach the browser).

One line: **the code is a claim ticket shouted in public, the token is handed over privately.**

---

## 5. Which flows use PKCE

| Flow | PKCE? | Why |
|---|---|---|
| Authorization Code | Yes (required for public clients, recommended for all) | The code passes through the browser and can be stolen |
| Client Credentials | No | No browser, no redirect, no code to steal. The secret is sent directly to Keycloak. |
| Refresh token | No | Not a login. It is a direct call from the app to Keycloak. |
