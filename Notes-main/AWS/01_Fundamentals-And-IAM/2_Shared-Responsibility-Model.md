# 2. Shared Responsibility Model

## Concept
> **AWS secures the cloud itself. You secure what you put in the cloud.**

| AWS ("security OF the cloud") | You ("security IN the cloud") |
|---|---|
| Physical data centers, power, cooling | Your code and its vulnerabilities |
| Hardware, network, hypervisor | **IAM**: who can access what |
| Managed service internals (RDS engine, S3 internals) | Your data: encryption, backups, classification |
| Host patching under Lambda/Fargate | OS patching on **EC2** |
| | Network rules (security groups, public vs private) |
| | App config: secrets, TLS, logging |

## The line moves with the service type
| Service | AWS manages | You manage |
|---|---|---|
| EC2 (IaaS) | Hardware, hypervisor | OS, patches, runtime, app, firewall, data |
| RDS (managed) | OS, DB patching, backups, Multi-AZ | DB users, network access, encryption settings, queries, schema |
| Lambda / Fargate | OS, runtime, scaling, servers | Your code, IAM role, secrets, data |
| S3 | Durability, infrastructure | Bucket policy, public access, encryption, what you upload |

More managed = less for you, but **never zero**. Code, data, permissions are always yours.

## Real examples
- **Public S3 bucket leak**: S3 worked as configured -> customer's fault. Most real breaches are misconfiguration, not AWS hacks.
- **RDS**: AWS patches SQL Server engine and takes backups. Port 1433 open to `0.0.0.0/0` with weak `sa` password -> your fault.
- **EC2 vs Fargate**: unpatched OS on EC2 is yours; on Fargate AWS patches the host. One reason teams move to Fargate/Lambda.

## .NET angle (always your job)
- No secrets in code / `appsettings.json` -> Secrets Manager / Parameter Store.
- No hardcoded access keys -> IAM roles.
- Validate input, prevent SQL injection.
- Encryption at rest and in transit.

## Memory trick
**AWS: the building. You: what you put in it and who gets the keys.**

---
# Interview Q&A

**Q1. What is the shared responsibility model?**
AWS is responsible for security *of* the cloud: physical infrastructure, hardware, managed service internals. The customer is responsible for security *in* the cloud: IAM, data, encryption, network configuration, application code. The split shifts with the service: on EC2 I patch the OS, on RDS AWS does, on Lambda I only own code and permissions.

**Q2. A customer's S3 data leaked. Whose fault?**
Usually the customer's. S3 is secure by default; leaks come from misconfigured bucket policies or public access, which is the customer side.

**Q3. How does responsibility differ between EC2, RDS and Lambda?**
EC2: I manage OS, patches, app. RDS: AWS manages OS, engine patching, backups; I manage users, network, schema, encryption settings. Lambda: AWS manages everything below my code; I manage code, IAM role, secrets.

**Q4. Does using a managed service remove your security responsibility?**
No. It reduces the surface (no OS patching) but IAM, data protection, network exposure and application security remain mine.

**Q5. Name three things you are always responsible for, whatever the service.**
IAM/permissions, data (classification and encryption choices), and application code/configuration (secrets, TLS).

**Q6. Why do teams prefer Fargate/Lambda from a security view?**
AWS patches the underlying host and runtime, shrinking what the team must secure and reducing missed-patch risk.
