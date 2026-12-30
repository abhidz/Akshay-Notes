# 4. AWS WAF (Web Application Firewall)

## Problem
A public e-commerce API faces:
- **SQL injection:** `?id=1' OR '1'='1`
- **XSS:** `<script>` in a review field
- **Bots:** price scraping, credential stuffing on `/login`
- **Floods:** 10,000 req/s from one IP
- Traffic from countries you don't serve

Your .NET code must validate input anyway, but you want to **block bad traffic before it reaches the app** and uses CPU.

## Solution: WAF
Inspects **HTTP requests (Layer 7)** and allows, blocks, counts or challenges them based on rules.

**Attaches to:** CloudFront, ALB, API Gateway, AppSync, Cognito user pools. **Not** directly to EC2 or a Fargate task; put it on the ALB or CloudFront in front.
```
User -> CloudFront (+WAF) -> ALB (+WAF) -> Fargate tasks
        bad requests are blocked here and never reach the .NET API
```

## Web ACL, rules, actions
| Part | Meaning |
|---|---|
| **Web ACL** | Container attached to the ALB/CloudFront |
| **Rule** | Condition: IP, URI path, header, body, country, SQL pattern |
| **Action** | **Allow**, **Block**, **Count** (log only), **CAPTCHA / Challenge** |
| **Default action** | When nothing matches (usually Allow) |

Rules run in priority order; the first terminating match decides.

## Rule types
| Type | Example |
|---|---|
| **AWS Managed Rules** | Maintained by AWS: Core rule set (OWASP top 10), SQLi, known bad inputs, IP reputation, Bot Control |
| **Rate-based** | Block an IP sending > 2,000 requests per 5 minutes |
| **Geo match** | Allow/block countries |
| **IP set** | Allowlist office, blocklist attackers |
| **Custom** | Block empty `User-Agent`, body > 8 KB |

**Best practice:** start a new rule in **Count**, check logs for false positives, then switch to **Block**. Blocking real customers is worse than no rule.

## E-commerce example
```
Rule 1: Managed - IP reputation               -> Block
Rule 2: Managed - Core rule set (OWASP)       -> Block
Rule 3: Managed - SQL injection               -> Block
Rule 4: Rate limit /login 100 req/5min/IP     -> Block   (credential stuffing)
Rule 5: Bot Control on /products              -> Challenge (price scraping)
Default: Allow
```

## What WAF is NOT
| Not | Use instead |
|---|---|
| L3/L4 network DDoS protection | **AWS Shield** (Standard free and automatic; Advanced paid) |
| A replacement for input validation | Parameterized queries / EF Core / validation still required |
| Authentication / authorization | Cognito / JWT |
| Port/IP filtering inside the VPC | **Security Groups and NACLs** (day 3) |

Memory trick: Security Group/NACL = guard at the **door** (ports, IPs, L3/L4). WAF = guard who **reads the request** (L7). Shield = protection against huge **floods**.

## Cost and logging
Cost: per Web ACL/month + per rule/month + per million requests; managed groups and Bot Control extra. Send logs to **CloudWatch Logs, S3 or Kinesis Firehose** to see what is blocked and tune rules.

## Interview line
"I put WAF on the ALB or CloudFront with AWS managed rule sets for the OWASP top 10 plus a rate-based rule on login to stop credential stuffing. New rules start in count mode, then block. WAF filters HTTP content, Shield handles network-level DDoS, security groups handle ports. It complements input validation in the app, it doesn't replace it."

---
# Interview Q&A

**Q1. What does WAF protect against and at which layer?**
Layer 7 attacks: SQL injection, XSS, bots, request floods, bad IPs/countries, using managed and custom rules.

**Q2. Where do you attach WAF for a Fargate API?**
On the ALB (or CloudFront / API Gateway) in front. It can't attach to a Fargate task directly.

**Q3. WAF vs Shield vs Security Group?**
WAF: HTTP content (L7). Shield: network/transport DDoS (L3/L4). Security Group: stateful port/IP allow rules per resource.

**Q4. How do you stop credential stuffing on /login?**
Rate-based rule scoped to `/login`, plus Bot Control / CAPTCHA, plus MFA and lockout in the app.

**Q5. How do you roll out a new rule safely?**
Count mode first, review logs for false positives, then Block.

**Q6. Does WAF replace input validation?**
No. Defense in depth: WAF blocks known patterns; the app still validates and uses parameterized queries.

**Q7. Which AWS managed rule sets would you enable first?**
Core rule set (OWASP), SQL database rules, known bad inputs, Amazon IP reputation list.
