# 4. Roles vs Access Keys, and how the C# SDK finds credentials

## Problem
Your app must call AWS (S3, SQS, DynamoDB). It needs credentials. How do you give them safely?

## Option A: Access keys (avoid)
- `AccessKeyId` + `SecretAccessKey` of an IAM user. **Long-lived**, never expire until rotated.
- Risks: committed to Git, left in `appsettings.json`, leaked in logs/images, hard to rotate. Bots scan GitHub for them; a leaked key can be abused within minutes.

## Option B: IAM role (use this)
- Role attached to the compute (ECS task role, Lambda execution role, EC2 instance profile).
- AWS injects **temporary credentials** (auto-rotated) via a local metadata endpoint.
- Nothing to store, nothing to leak, nothing to rotate.

| | Access keys | Role |
|---|---|---|
| Lifetime | Permanent | Temporary (minutes-hours) |
| Stored where | Config / env var | Nowhere (injected) |
| Rotation | Manual | Automatic |
| Leak impact | Severe | Limited to expiry |
| Use for | Last resort | Apps / services (default) |

## How the .NET SDK finds credentials (default credential chain)
You write **no credential code**:
```csharp
var s3 = new AmazonS3Client();   // region from AWS_REGION / config
var sqs = new AmazonSQSClient();
```
The SDK searches in order and stops at the first hit:
1. Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
2. Shared credentials file `~/.aws/credentials` / profile (`AWS_PROFILE`), including SSO profile
3. Container credentials (**ECS/Fargate task role**)
4. EC2 instance profile (metadata service)
(Lambda reads its execution role from environment variables injected by the runtime.)

So **the same code** works everywhere:
| Where it runs | Credentials come from |
|---|---|
| Your laptop | `aws sso login` profile |
| ECS/Fargate | Task role |
| Lambda | Execution role |
| EC2 | Instance profile |

With DI in ASP.NET Core:
```csharp
builder.Services.AddDefaultAWSOptions(builder.Configuration.GetAWSOptions());
builder.Services.AddAWSService<IAmazonS3>();
builder.Services.AddAWSService<IAmazonSQS>();
```

## Local development
- Run `aws configure sso` then `aws sso login --profile dev`; set `AWS_PROFILE=dev`.
- Never put prod keys on a laptop. Use a dev account.

## Production rules
- Zero access keys in code, config, Docker images, CI logs.
- If keys are unavoidable (e.g. an external system calling in), rotate regularly, scope tightly, store in Secrets Manager.
- CI/CD (GitHub Actions) should use **OIDC to assume a role**, not stored keys.
- Leaked key response: deactivate immediately, rotate, check CloudTrail for misuse.

---
# Interview Q&A

**Q1. How does your app running on AWS get credentials to call S3?**
Through an IAM role attached to the compute (ECS task role, Lambda execution role, or EC2 instance profile). AWS injects temporary credentials and the SDK picks them up through the default credential chain. No keys in code or config.

**Q2. Why are access keys bad?**
They are long-lived and easily leaked via Git, logs or images, and rotation is manual. A role's credentials are temporary and auto-rotated.

**Q3. What is the default credential provider chain?**
The SDK tries, in order: environment variables, shared credentials/profile file, container credentials (task role), then EC2 instance profile, and uses the first it finds. That is why the same code runs unchanged on a laptop and in production.

**Q4. How do you run the app locally against AWS?**
Use an SSO or named profile (`aws sso login`, `AWS_PROFILE`) against a dev account. Never use production keys locally.

**Q5. A developer committed an access key to GitHub. What do you do?**
Deactivate and delete the key immediately, rotate it, review CloudTrail for unauthorized activity, and remove it from Git history. Then prevent a repeat by using roles and secret scanning.

**Q6. How should CI/CD authenticate to AWS?**
With OIDC federation: the pipeline assumes an IAM role for a short session, so no stored keys.
