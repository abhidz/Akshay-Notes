# 1. Where Do You Store Secrets? Secrets Manager and Parameter Store

## Problem
`OrderService` needs a SQL Server password, a payment-gateway API key and a JWT signing key. Where do they live?

| Bad place | Why |
|---|---|
| Code or git | Anyone with repo access sees it; stays in history forever |
| `appsettings.json` baked into the image | Anyone who can pull the image reads it |
| Plain env var in the Task Definition | Visible in console/API to anyone who can describe the task |
| Shared file / Word doc | Untraceable |

**Rule:** the secret is never in the image or git. The app gets it at runtime from a secured store.

## Solution: AWS Secrets Manager
- **Encrypted** at rest with KMS.
- **IAM-controlled**: only OrderService's Task Role may read `prod/orderservice/db`.
- **Automatic rotation** (e.g. DB password every 30 days via a Lambda; built-in for RDS).
- **Audit**: CloudTrail logs who read which secret and when.
- **Versioning**: `AWSCURRENT` / `AWSPREVIOUS` stages.
- Cost: ~$0.40 per secret per month + ~$0.05 per 10,000 API calls.

## Secrets Manager vs Parameter Store (common question)
| | **Secrets Manager** | **SSM Parameter Store** |
|---|---|---|
| Purpose | Secrets (passwords, keys) | Config and secrets |
| Auto rotation | **Yes** | No |
| Cost | ~$0.40/secret/month | Standard tier **free** |
| Value size | 64 KB | 4 KB (standard) |
| Encryption | Always (KMS) | Optional (`SecureString`) |
| Cross-account sharing | Yes | Limited |

Rule of thumb: needs rotation (DB password) -> Secrets Manager. Plain config (flags, URLs, page size) -> Parameter Store.

## Getting it into the app (ECS)
Task Definition references the secret; it does not contain the value:
```json
"secrets": [
  { "name": "ConnectionStrings__Orders",
    "valueFrom": "arn:aws:secretsmanager:ap-south-1:123456789:secret:prod/orderservice/db" }
]
```
ECS injects it as an env var when the task **starts**. The **Task Execution Role** needs `secretsmanager:GetSecretValue`.

## Or fetch in C# code
```csharp
var client = new AmazonSecretsManagerClient();   // credentials from the Task Role
var response = await client.GetSecretValueAsync(new GetSecretValueRequest
{
    SecretId = "prod/orderservice/db"
});
var connString = response.SecretString;
```
Cache in memory and refresh periodically; never call on every request (slow, costs money). A configuration provider (e.g. `Kralizek.Extensions.Configuration.AWSSecretsManager`) can load secrets into `IConfiguration`.

## Catch: injected env vars go stale after rotation
```
Day 0   App starts, reads password P1 into an env var
Day 30  Secrets Manager rotates the DB password to P2
Day 30+ DB accepts P2; the app still sends P1 -> login failures
```
### Fixes
1. **Fetch in code, cache briefly, refresh on auth failure** (default answer for .NET):
```csharp
public class DbSecretProvider
{
    private readonly IAmazonSecretsManager _client = new AmazonSecretsManagerClient();
    private string? _cached;
    private DateTime _fetchedAt;

    public async Task<string> GetAsync(bool forceRefresh = false)
    {
        if (forceRefresh || _cached == null || DateTime.UtcNow - _fetchedAt > TimeSpan.FromMinutes(15))
        {
            var r = await _client.GetSecretValueAsync(
                new GetSecretValueRequest { SecretId = "prod/orderservice/db" });
            _cached = r.SecretString;
            _fetchedAt = DateTime.UtcNow;
        }
        return _cached;
    }
}
```
On "login failed": call `GetAsync(forceRefresh: true)` and retry. Even without that, the cache expires in 15 minutes.

2. **Alternating-users rotation**: two DB users (A/B). Rotate the inactive user's password, then switch the secret to it. The old user stays valid for a full cycle, so apps holding old credentials keep working while they refresh. (Single-user rotation changes the password in place: a short failure window.)
3. **Force redeploy after rotation** (EventBridge -> `ecs update-service --force-new-deployment`): works with env injection but clumsy.

Best: Fix 1 + Fix 2 together.

## What goes where
| Value | Where | Why |
|---|---|---|
| Rotating secret (DB password) | Fetch in C# code, cache, refresh | Env var goes stale |
| Non-rotating secret (payment key, JWT key) | Secrets Manager injected via the `secrets` block | Read once, never changes under the app; restart tasks after a manual change |
| Plain non-sensitive config (`ASPNETCORE_ENVIRONMENT`, URLs, flags) | `environment` env var or Parameter Store | Nothing to protect |

```json
"environment": [
  { "name": "ASPNETCORE_ENVIRONMENT", "value": "Production" },
  { "name": "PageSize", "value": "20" }
],
"secrets": [
  { "name": "PaymentApiKey", "valueFrom": "arn:aws:secretsmanager:...:secret:prod/payment-key" }
]
```
A secret must never be a plain-text `environment` value (visible in the task definition); use `secrets` so only the ARN appears.

## Interview line
"No secrets in code, images or plain env vars. Secrets Manager holds them, with rotation for DB credentials. The task role grants read access to that one secret, the app fetches (or ECS injects) it at runtime, and CloudTrail audits access. Plain config goes in Parameter Store."

---
# Interview Q&A

**Q1. Where do you store secrets on AWS?**
Secrets Manager (rotation, KMS, IAM, audit); Parameter Store SecureString for cheaper/simple cases. Never code, git, image or plain env vars.

**Q2. Secrets Manager vs Parameter Store?**
Secrets Manager: built-in rotation, 64 KB, paid per secret. Parameter Store: free standard tier, 4 KB, no rotation; best for config.

**Q3. How does a container get a secret without a hardcoded key?**
The Task Definition `secrets` block (execution role pulls it at start) or the SDK in code using the Task Role. No access keys.

**Q4. Why can a rotated DB password break a running ECS task?**
Env-var injection happens once at startup, so the task keeps the old password. Fetch in code with a short cache and refresh on auth failure; use alternating-users rotation for zero downtime.

**Q5. Which role needs access for the `secrets` block vs the SDK call?**
`secrets` block: Task **Execution** Role. SDK call in code: Task Role.

**Q6. How do you know who read a secret?**
CloudTrail logs every `GetSecretValue`.

**Q7. How do you handle a leaked secret?**
Rotate immediately (new version), revoke old credentials, review CloudTrail for usage, then fix how it leaked.
