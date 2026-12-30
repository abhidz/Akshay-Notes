# 1. Api-To-Api: Overview and Setup

Folder: `AuthPoc/3-Api-To-Api/` (solution: [Demo.Worker.slnx](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker.slnx))

## What we built

A background Worker (`Demo.Worker`) calls Demo.Api with **no user and no browser**. It authenticates as a service using the OAuth2 **Client Credentials** grant (theory: [6_OAuth2-Client-Credentials.md](../6_OAuth2-Client-Credentials.md)).

```mermaid
sequenceDiagram
    participant W as Demo.Worker
    participant K as Keycloak
    participant A as Demo.Api
    W->>K: POST /token (grant_type=client_credentials, client_id, client_secret)
    K-->>W: access_token (300 s, no refresh_token)
    W->>A: GET /cases (Authorization: Bearer ...)
    A->>A: validate signature, iss, aud, exp; policy CaseRead
    A-->>W: 200
    Note over W: token cached; the next call reuses it
```

Demo.Api needed **no code change**. It validates a service token exactly like a user token.

## Step 1: Keycloak client `ec-service-client`

| Setting | Value | Why |
|---|---|---|
| Client authentication | On | Confidential client, it gets a secret. A backend can keep a secret safe (the browser app could not) |
| Service accounts roles | On | Creates a hidden user `service-account-ec-service-client`. That becomes `sub` and `preferred_username` of the token |
| Standard flow | Off | No browser, no redirect |
| Direct access grants | Off | No passwords |
| Default scope `ec-api-audience` | Added | Puts `ec-api` into `aud`. Demo.Api rejects a token without it (401) |
| Default scope `case.read` | Added | Puts `case.read` into `scope`. The `CaseRead` policy needs it (403 without) |

Why **Default** and not Optional: the Worker sends only `grant_type`, `client_id` and `client_secret`. It never requests scopes, so they must be added automatically.

## Step 2: Keep the secret out of Git

Secret file: [appsettings.Development.json](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/appsettings.Development.json), listed in the root `.gitignore` (line 3), so it is never committed. `appsettings.json` has an empty `ClientSecret`.

```json
{ "ServiceAuth": { "ClientSecret": "<secret>" } }
```

Other option we discussed: `dotnet user-secrets set "ServiceAuth:ClientSecret" "..."`. It writes `%APPDATA%\Microsoft\UserSecrets\authpoc-demo-worker\secrets.json` (the folder name is the `UserSecretsId` in the `.csproj`). Both work only in the Development environment. In production use environment variables or a vault.

## Gotcha: Hosting environment was Production

First run gave `401` with `Hosting environment: Production`.

- A Worker project has no `launchSettings.json`, so `dotnet run` uses **Production**. (Web projects get one by default.)
- In Production, `appsettings.Development.json` and user-secrets are not loaded, so the secret was empty and Keycloak returned 401 on the token call (`ServiceTokenProvider.cs`, `EnsureSuccessStatusCode`).
- Fix: [Properties/launchSettings.json](../../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Properties/launchSettings.json) sets `DOTNET_ENVIRONMENT=Development`.

## How to run

1. Keycloak running, Demo.Api running (`dotnet run --launch-profile http`, port 5169).
2. In `Demo.Worker`: `dotnet run`.
3. Expected log:
   ```
   Hosting environment: Development
   Fetched new service token, expires in 300s
   GET /cases -> 200
   ```

## Results we saw

| Check | Result |
|---|---|
| Worker log | token fetched once, `GET /cases -> 200` |
| `refresh_token` in the token response | empty. A service has no refresh token and simply asks again |
| `/cases` with the service token | 200 |
| `/admin/ping` with the service token | 403. Valid token, but no `admin` role |

Authentication (who) and authorization (what it may do) apply to services the same way as to users.

## Windows PowerShell 5.1 note

`Invoke-WebRequest -SkipHttpErrorCheck` exists only in PowerShell 7. In 5.1 a 403 throws, so catch it and read `$_.Exception.Response.StatusCode`.
