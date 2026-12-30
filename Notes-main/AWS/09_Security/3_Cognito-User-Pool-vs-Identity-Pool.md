# 3. Cognito: User Pool vs Identity Pool

## Problem
1. Customers must sign up, log in, reset passwords, use MFA or "Login with Google". Building it yourself (password hashes, verification, tokens, brute-force protection) is risky.
2. A client (mobile app) sometimes needs to call **AWS services directly** (e.g. S3), which needs AWS credentials.

Cognito solves these with two separate components.

## Component 1: User Pool = authentication (who are you)
A **user directory + login service**: sign-up/sign-in, email/phone verification, forgot password, MFA, social/enterprise login (Google, Facebook, Apple, SAML/OIDC), optional hosted login page, attributes and **groups** (`admin`, `customer`).

It is the same kind of thing as **Keycloak / Okta / Auth0**. For a normal .NET API, the User Pool alone is your IdP.

| Token | Contains | Use |
|---|---|---|
| **ID token** | Identity claims (email, name, `cognito:groups`) | Tell the app who the user is |
| **Access token** | Scopes, groups | Sent to your API: `Authorization: Bearer ...` |
| **Refresh token** | Long-lived | Get new tokens without logging in |

The API **validates the JWT** (signature via Cognito's public keys / JWKS); it does not call Cognito per request.
```
User -> Cognito login -> JWTs -> App -> API (Bearer access token) -> API verifies signature
```

AuthZ inside your app (roles/groups/scopes) is done from the JWT claims, exactly like Keycloak/Okta.

## C#: validate Cognito JWTs in ASP.NET Core
```csharp
builder.Services.AddAuthentication("Bearer")
    .AddJwtBearer("Bearer", o =>
    {
        o.Authority = "https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_AbC123";
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = false,   // access tokens carry client_id, not aud
            ValidateLifetime = true
        };
    });

builder.Services.AddAuthorization(o =>
    o.AddPolicy("AdminOnly", p => p.RequireClaim("cognito:groups", "admin")));

app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/orders", () => "ok").RequireAuthorization();
app.MapDelete("/products/{id}", (int id) => "deleted").RequireAuthorization("AdminOnly");
```
`Authority` makes .NET fetch the public keys automatically. Nothing Cognito-specific except the issuer URL.

## Component 2: Identity Pool = AWS credentials for clients
Why it exists: your API trusts a JWT, but **AWS services (S3, DynamoDB, SQS) do not**. They only accept **AWS credentials** (access key, secret, session token; SigV4).

```
Normal flow (no Identity Pool):
  Phone -> Order API (JWT) -> API calls S3 using its own Task Role -> S3
  The phone never touches S3.

Direct flow (Identity Pool):
  Phone ------------------------------------> S3
  Phone has no AWS credentials; can't make an IAM user per customer; can't embed your keys.
```
The Identity Pool trades a login token for **temporary AWS credentials** (via STS, ~1 hour) tied to an **IAM role**:
```
Phone gives Identity Pool its Cognito JWT -> "valid logged-in customer"
-> STS returns temp credentials for role AuthenticatedUserRole
-> Phone calls S3 directly with them
```
Example role policy: allow `s3:PutObject` only on `uploads/${cognito-identity.amazonaws.com:sub}/*` so each user writes only to their own folder. Optional **unauthenticated (guest) role** with minimal permissions.

So it is not "authN vs authZ": it is **converting a login token into AWS credentials for clients that call AWS directly**.

## User Pool vs Identity Pool
| | **User Pool** | **Identity Pool** |
|---|---|---|
| Answers | Who is this user? (authentication) | What AWS resources can they touch? |
| Output | **JWTs** (ID, access, refresh) | **Temporary AWS credentials** (IAM role) |
| Used for | Login, protecting **your API** | Direct client access to S3/DynamoDB/IoT |
| User directory? | **Yes** | No |
| Login source | Itself, Google, SAML... | A User Pool, Google, Apple, etc. |

Memory trick: User Pool = **who you are**. Identity Pool = **what AWS lets you do**.

## Which one when (e-commerce)
| Situation | Needs |
|---|---|
| Web/mobile login + protect Order API | User Pool only (most common) |
| App uploads via a **presigned URL** from your API | User Pool only |
| App must call S3/DynamoDB **directly**, per-user limits | User Pool + Identity Pool |

Most backends skip Identity Pools because presigned URLs (day 2) cover the S3 upload case.

## Other things to know
- **Cognito vs Keycloak / Auth0 / Entra ID:** Cognito is cheap and AWS-integrated but less customizable; good for customer-facing (CIAM) apps.
- **Lambda triggers:** pre sign-up, post-confirmation (create the user row in your DB), pre-token generation (add custom claims).
- **ALB and API Gateway** integrate natively: authenticate before traffic reaches your service.
- **Groups map to roles**: RBAC.
- Pricing per monthly active user (MAU), with a free tier.

## Interview line
"A Cognito User Pool is the user directory and login service. It issues JWTs which my ASP.NET API validates against the pool's issuer. An Identity Pool exchanges a login token for temporary AWS credentials tied to an IAM role, so clients can call AWS directly. For a normal API I only need the User Pool."

---
# Interview Q&A

**Q1. User Pool vs Identity Pool?**
User Pool authenticates and issues JWTs (directory, login, MFA, social). Identity Pool swaps a login token for temporary AWS credentials via IAM roles.

**Q2. Mobile app must upload directly to S3 for logged-in users only. Which component?**
Identity Pool (the User Pool only gives a JWT, which S3 can't use). Alternative: API returns a presigned URL, no Identity Pool needed.

**Q3. How does your API validate a Cognito token?**
JWT bearer with the pool's issuer as Authority; signature checked with the pool's JWKS public keys; check expiry, issuer, and groups/scopes. No call to Cognito per request.

**Q4. ID token vs access token?**
ID token = who the user is (for the client). Access token = authorization for calling the API (scopes/groups). Send the access token to the API.

**Q5. How do you do roles (admin/customer)?**
Cognito groups -> `cognito:groups` claim -> ASP.NET authorization policy.

**Q6. Cognito vs Keycloak/Okta?**
Same core role (IdP issuing JWTs). Cognito: managed, cheap, AWS-native, less customizable. Keycloak: self-hosted, very flexible. Okta/Auth0: rich enterprise features, costlier.

**Q7. How do you add a user row in your DB after sign-up?**
Post-confirmation Lambda trigger.
