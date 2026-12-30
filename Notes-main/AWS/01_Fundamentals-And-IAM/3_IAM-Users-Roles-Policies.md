# 3. IAM: Users, Groups, Roles, Policies

IAM = **Identity and Access Management**. Answers two questions: **who are you?** and **what can you do?** IAM is **global** (not per region) and free.

## The 4 building blocks
| Item | What | Example |
|---|---|---|
| **User** | A long-lived identity for a **person** | `akshay` (console login) |
| **Group** | A set of users sharing permissions | `Developers` |
| **Role** | An identity **assumed temporarily** by a person, service or app. No password or permanent keys | `OrderApiRole` used by the ECS task |
| **Policy** | A JSON document that **allows or denies** actions on resources | "Allow `s3:GetObject` on bucket X" |

Policies are attached to users, groups or roles.

## Policy anatomy
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::ecom-invoices/*"
  }]
}
```
- **Effect**: Allow / Deny
- **Action**: the API call (`service:Operation`)
- **Resource**: which thing (ARN)
- Optional **Condition**: e.g. only from a certain IP, only with MFA

## Evaluation rules
1. Default = **deny everything**.
2. An explicit **Allow** opens access.
3. An explicit **Deny always wins**, over any Allow.

## Identity-based vs resource-based policies
- **Identity-based**: attached to a user/role ("this role may read bucket X").
- **Resource-based**: attached to the resource (S3 bucket policy, SQS queue policy: "this role/account may access me"). Used for cross-account access.

## Roles: the production default
A **role** has:
- **Permissions policy**: what it can do.
- **Trust policy**: *who may assume it* (e.g. `ecs-tasks.amazonaws.com`, `lambda.amazonaws.com`, another account).

Flow: service asks **STS** (Security Token Service) -> gets **temporary credentials** (access key + secret + session token, valid minutes to hours, auto-rotated).

```
ECS task (OrderApi) --assume--> OrderApiRole --temp creds--> S3 / DynamoDB / SQS
```

## E-commerce example
| Who | Role / permission |
|---|---|
| Order API (Fargate) | `OrderApiRole`: read/write DynamoDB `orders`, send to SQS `order-events` |
| Invoice Lambda | `InvoiceLambdaRole`: read SQS, write S3 `invoices/*` |
| Developer | Group `Developers`: read-only prod, full dev |
| Admin | MFA required |

## Real-world rules
- **Never use the root account** for daily work. Lock it with MFA.
- Humans -> SSO / IAM Identity Center. Apps -> **roles**. IAM users with keys are a last resort.
- Enable **MFA** for humans.
- Avoid `"Action": "*"` and `"Resource": "*"`.

---
# Interview Q&A

**Q1. User vs Role?**
A user is a long-lived identity for a person with permanent credentials. A role has no permanent credentials; it is assumed temporarily by a person, AWS service or app and gets short-lived credentials from STS. Applications should always use roles.

**Q2. What is a policy? What are its parts?**
A JSON document defining permissions: Effect (Allow/Deny), Action, Resource, and optional Condition.

**Q3. What happens if one policy allows and another denies?**
An explicit Deny always wins. Without any Allow, the default is deny.

**Q4. Identity-based vs resource-based policy?**
Identity-based is attached to a user/role. Resource-based is attached to the resource (S3 bucket policy, SQS policy) and is how you grant cross-account access.

**Q5. What is a trust policy?**
The part of a role that defines who may assume it (for example `lambda.amazonaws.com` or another AWS account).

**Q6. What is STS?**
Security Token Service. It issues temporary credentials when a role is assumed.

**Q7. Is IAM regional?**
No, it is global.

**Q8. Why not use the root account?**
It has unrestricted access that cannot be limited. Use it only for a few account-level tasks, with MFA, and create IAM identities for everything else.
