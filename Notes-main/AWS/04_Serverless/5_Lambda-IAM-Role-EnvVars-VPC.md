# 5. Lambda Settings: IAM Role, Environment Variables, VPC

## 1. Execution role (IAM)
Every Lambda runs **as a role**; the role decides what the code may call.
```
Function ProcessInvoice
  Execution role: InvoiceLambdaRole
    |- trust policy:  lambda.amazonaws.com may assume it
    '- permissions:   s3:GetObject on invoices/*, dynamodb:PutItem on orders, logs:* (CloudWatch logs)
```
- `AWSLambdaBasicExecutionRole` = managed policy that only allows writing logs; add the rest.
- **One role per function**, least privilege. Never one shared admin-like role.
- C#: no credentials in code, `new AmazonS3Client()` uses the role.

**Second, separate permission: who may invoke the function** = **resource-based policy** on the function (like a bucket policy). Adding an S3 / API Gateway trigger makes AWS add it automatically ("allow s3.amazonaws.com to invoke ProcessInvoice from bucket ecom-invoices").
| Direction | Policy |
|---|---|
| What the function can do | Execution role |
| Who can invoke the function | Resource-based policy |

## 2. Environment variables
```
TABLE_NAME=orders   QUEUE_URL=https://sqs.ap-south-1.amazonaws.com/123/order-events   STAGE=prod
```
```csharp
var table = Environment.GetEnvironmentVariable("TABLE_NAME");
```
- Encrypted at rest but visible to anyone who can read the function config.
- **Not for secrets** (Stripe key, DB password) -> **Secrets Manager** / SSM Parameter Store (Day 9).
- Pattern: env var holds the secret's **name** (`STRIPE_SECRET_ID=prod/stripe`); function reads the secret **once at startup** (static init) and caches it, not per call.
- Changing a variable restarts environments.

## 3. VPC
**Default: Lambda runs outside your VPC**: normal internet access, can call S3, DynamoDB, SQS, Stripe. Cannot reach private resources (RDS, Redis in private subnets).

To reach them, attach to the VPC:
```
VPC: vpc-ecom | Subnets: private-a, private-b (2 AZs) | Security group: sg-lambda
Lambda (private subnet) -> local route -> RDS (private-data subnet); sg-db allows 1433 from sg-lambda
```
**Catch: once attached, no internet unless provided.**
| Need | Solution |
|---|---|
| Stripe / any internet API | NAT Gateway (`0.0.0.0/0 -> NAT`, NAT in public subnet) |
| S3 / DynamoDB | VPC **Gateway Endpoint** (free) |
| SQS, Secrets Manager, etc. | **Interface endpoint** or NAT |

Rule:
```
Needs RDS/Redis/private resources? -> attach to VPC (+ NAT or endpoints)
Only AWS services + internet?       -> stay outside the VPC (simpler, cheaper)
```
Don't attach "for security" if no private resource is needed. (VPC cold starts are largely fixed today.)

## 4. Other settings
| Setting | Purpose |
|---|---|
| Layers | Shared libraries/dependencies packaged separately |
| DLQ / destinations | Where failed async events go |
| Reserved concurrency | Cap a function |
| Timeout / memory | Tune with real metrics |
| Versions & aliases | Immutable versions; alias `prod -> v5`; safe rollback and gradual traffic shifting |

---
# Interview Q&A

**Q1. How does a Lambda get permissions to call S3/DynamoDB?**
Its execution role; least privilege, one role per function, no keys in code.

**Q2. Execution role vs resource-based policy?**
Execution role = what the function can do. Resource-based policy = who may invoke it.

**Q3. Where do you keep secrets for a Lambda?**
Secrets Manager (or SSM Parameter Store), fetched once at startup and cached; env vars hold only the secret's name/config.

**Q4. When do you attach a Lambda to a VPC?**
Only to reach private resources like RDS or Redis. Otherwise leave it outside.

**Q5. Lambda in a VPC can't call Stripe. Why and fix?**
Private subnet has no internet route; add a NAT Gateway (and endpoints for AWS services to cut NAT cost).

**Q6. Lambda reads private RDS and calls Stripe. What do you add?**
VPC attachment (private subnets + sg-lambda), sg-db rule from sg-lambda, NAT for Stripe.

**Q7. What are versions and aliases for?**
Immutable code versions plus a movable pointer (`prod`) for safe deploys, rollbacks and canary traffic shifting.
