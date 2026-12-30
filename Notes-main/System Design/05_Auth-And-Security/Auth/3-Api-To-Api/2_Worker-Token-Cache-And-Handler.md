# 2. Api-To-Api: Worker Code (token cache and DelegatingHandler)

All code under `AuthPoc/3-Api-To-Api/Demo.Worker/`.

## The idea

Nobody calling the API should deal with tokens. Two pieces split the job:

| Piece | Job |
|---|---|
| `ServiceTokenProvider` | Get a token from Keycloak, cache it, re-fetch before it expires |
| `BearerTokenHandler` | A `DelegatingHandler` that puts the token on every outgoing request |

`Worker.cs` just calls `http.GetAsync("/cases")` and never sees a token.

## ServiceTokenProvider: [ServiceTokenProvider.cs](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs)

| Line | What | Why |
|---|---|---|
| [L18](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L18) `ExpirySkew = 30 s` | Treat the token as expired 30 s early | The token must not expire while a request is in flight |
| [L26](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L26) first `IsValid()` | Fast path, return the cached token | No Keycloak call on most requests |
| [L32](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L32) `_lock.WaitAsync` | Only one caller fetches | Without it, many parallel requests at expiry would all hit Keycloak at once |
| [L35](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L35) second `IsValid()` | Check again inside the lock | Another caller may have fetched while we waited (double-checked locking) |
| [L45](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L45) `grant_type=client_credentials` | The form body with client id and secret | This is the whole Client Credentials request |
| [L50](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L50) `EnsureSuccessStatusCode` | Throw on a non-2xx | A wrong secret shows up here as 401 |
| [L56](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs#L56) `_expiresAt` | `now + expires_in - skew` | With 300 s lifetime, a new token is fetched at about 270 s |

No refresh token exists for this grant. "Refresh" means asking Keycloak again with the secret.

## BearerTokenHandler: [BearerTokenHandler.cs](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/BearerTokenHandler.cs)

[L14](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/BearerTokenHandler.cs#L14) sets `request.Headers.Authorization = Bearer <token>`, then passes the request on. It runs for every request of the `demo-api` client.

## Wiring: [Program.cs](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs)

| Line | What | Why |
|---|---|---|
| [L5](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs#L5) `Configure<ServiceAuthOptions>` | Bind the `ServiceAuth` config section | Endpoint, client id and secret from config |
| [L8](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs#L8) `AddHttpClient("keycloak-token")` | Plain client for the token call, **no handler** | If it had `BearerTokenHandler`, getting a token would need a token and the handler would call itself forever |
| [L9](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs#L9) `AddSingleton<ServiceTokenProvider>` | One instance for the app | The cache must be shared, a per-request instance would cache nothing |
| [L12](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs#L12) `AddTransient<BearerTokenHandler>` | Handlers are created per client handler lifetime | Standard for `DelegatingHandler` |
| [L13-L17](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs#L13) `AddHttpClient("demo-api")` + `AddHttpMessageHandler` | Named client with base URL and the handler | Every call through it carries the token |
| [L19](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Program.cs#L19) `AddHostedService<Worker>` | Runs the loop | Calls `/cases` every 30 s |

## Cache behaviour to expect

- First request: `Fetched new service token, expires in 300s`.
- Next requests: only `GET /cases -> 200`, no new fetch.
- At about 4.5 minutes: one new `Fetched` line.

## Same pattern for the real app (B2 step 8)

Each EC service gets its own client with only the scopes it needs (least privilege). The `ServiceTokenProvider` and `BearerTokenHandler` can move into a shared package.
