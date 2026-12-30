# 5. Least Privilege + Day 1 Rapid-Fire Q&A

## Least privilege
Give an identity **only the permissions it needs, on only the resources it needs, for only as long as it needs**.

### Bad vs good
```json
// BAD: "just make it work"
{ "Effect": "Allow", "Action": "*", "Resource": "*" }

// GOOD: Order API only needs these
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:Query"],
  "Resource": "arn:aws:dynamodb:ap-south-1:123456789012:table/orders"
}
```

### Why it matters (blast radius)
If the Order API is compromised:
- Admin-style role -> attacker can read every bucket, delete DBs, run crypto miners.
- Least-privilege role -> attacker can only touch the `orders` table.

### How to do it in practice
1. **Start narrow, add as needed.** (Not the other way round.)
2. **Scope by resource ARN**, not `*`.
3. **One role per service** (Order API, Invoice Lambda), never one shared role.
4. **Use Conditions** where useful (MFA required, source IP, tags).
5. **Review with tooling**: IAM Access Analyzer (finds unused permissions, public/cross-account access, can generate a policy from CloudTrail activity). Check "last accessed" data and remove unused permissions.
6. **Separate accounts** for dev/test/prod (an account is the strongest boundary).
7. **Permission boundaries / SCPs** (org-level guardrails) to cap what anyone can grant. Know the names only.

### Common production mistakes
- `AdministratorAccess` attached to an app role.
- One role shared by all microservices.
- Wildcard resources (`s3:*` on `*`).
- Stale permissions never removed.
- Long-lived keys for humans instead of SSO.

---
# Day 1 Rapid-Fire Q&A

**Q1. Region vs AZ?** Region = isolated geographic area; AZ = separate data center(s) inside it. Deploy Multi-AZ for HA, Multi-region only for DR/global needs.

**Q2. Why Multi-AZ by default, multi-region rarely?** AZ failures are common, replication is synchronous and automatic, and cost is low. Multi-region means async replication, write conflicts, 2x+ cost and heavy complexity for a rare event.

**Q3. Define RTO and RPO.** RTO = how fast we must recover. RPO = how much data loss we can tolerate.

**Q4. Shared responsibility model?** AWS secures the cloud (hardware, facilities, managed service internals); I secure what is in it (IAM, data, config, code). The split shifts with the service type.

**Q5. User vs Role?** User = long-lived identity for a person. Role = temporarily assumed identity for services/apps with auto-rotated credentials via STS.

**Q6. What is in a policy?** Effect, Action, Resource, optional Condition.

**Q7. Allow and Deny conflict?** Explicit Deny wins; default is deny.

**Q8. Identity-based vs resource-based policy?** Attached to the identity vs attached to the resource (bucket policy); the latter enables cross-account access.

**Q9. What is a trust policy?** Defines who can assume the role.

**Q10. How does an app on AWS authenticate?** An IAM role on the compute; the SDK credential chain picks up temporary credentials. No keys.

**Q11. Role works locally but AccessDenied on Fargate?** Check the task role's permissions policy (locally it used my own profile).

**Q12. What is least privilege and why?** Grant only needed actions on only needed resources; limits blast radius if a service is compromised.

**Q13. A role needs S3 read for one bucket. Write the policy.** `s3:GetObject` (and `s3:ListBucket` on the bucket ARN) with Resource scoped to that bucket, not `*`.

**Q14. How do you find over-permissioned roles?** IAM Access Analyzer and "last accessed" data; remove unused permissions and generate policies from actual CloudTrail usage.

**Q15. Why use separate AWS accounts for prod and dev?** Strongest isolation boundary; limits the blast radius of mistakes and compromises.

## Day 1 one-line summary
Multi-AZ for HA -> responsibility shifts by service -> roles over keys -> least privilege always.
