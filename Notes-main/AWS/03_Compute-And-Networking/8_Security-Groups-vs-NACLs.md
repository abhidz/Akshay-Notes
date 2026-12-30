# 8. Security Groups vs NACLs

## Problem
Route tables decide **where traffic can go**, not **who is allowed in**. You need a firewall: "internet reaches the load balancer on 443 only", "only the API talks to the DB on 1433".

## Security Group (SG): guard on each resource
Firewall attached to a **resource** (LB, API container, RDS).
- **Allow rules only** (no deny).
- **Default:** all inbound blocked, all outbound allowed.
- **Stateful:** if a call is allowed in, its reply is automatically allowed out (and vice versa).
- A rule = port + protocol + source (IP range **or another security group**).

## Referencing another security group
Rule can say "allow traffic from anything that has security group X":
```
sg-alb  Inbound: 443  from 0.0.0.0/0
sg-api  Inbound: 8080 from sg-alb
sg-db   Inbound: 1433 from sg-api

Internet -> [sg-alb] ALB -> [sg-api] API -> [sg-db] DB
```
IPs change as containers scale; the rule keeps working. Nobody reaches the DB except via the API, even from inside the VPC.

## NACL: guard at the subnet gate
Firewall at the **subnet boundary**, covers everything in the subnet.
| | Security Group | NACL |
|---|---|---|
| Attached to | Resource | Subnet |
| Rules | Allow only | Allow **and deny** |
| State | **Stateful** | **Stateless** (allow both directions; reply uses ephemeral ports 1024-65535) |
| Evaluation | All rules together | Numbered order, first match wins |
| Default | Block in, allow out | Default NACL allows everything |

## The checks stack
```
Route table (path exists?) -> NACL (subnet allows?) -> Security group (resource allows?)
```
All must say yes.

## What teams use
- SGs do ~95% of the work.
- Leave NACLs default unless you must **deny** something (e.g. block a malicious IP range).
- NACL mistakes are hard to debug; check the SG first.

## .NET API example (container on 8080)
```
sg-alb: in 443 from internet, out 8080 to sg-api
sg-api: in 8080 from sg-alb, out 443 anywhere (Stripe via NAT), out 1433 to sg-db
sg-db:  in 1433 from sg-api, nothing else inbound
```

## Mistakes
- `0.0.0.0/0` on 22 / 3389 / 1433 (classic breach).
- IP addresses instead of SG references for internal traffic.
- One SG for everything.
- Debugging NACLs when the problem is the SG.

---
# Interview Q&A

**Q1. Security group vs NACL?**
SG: resource-level, allow-only, stateful. NACL: subnet-level, allow and deny, stateless, ordered rules. SGs for normal control, NACLs for explicit denies.

**Q2. What does stateful mean?**
Return traffic for an allowed connection is automatically allowed, no rule needed.

**Q3. How do you restrict the DB to the API only?**
DB security group inbound rule on the DB port with source = the API's security group, not an IP.

**Q4. How do you block one malicious IP?**
NACL deny rule (SGs can't deny), or WAF at the edge.

**Q5. API can't reach DB; route and NACL fine. What next?**
DB security group: needs inbound 1433 from the API's SG (and API SG outbound allows it).

**Q6. Default SG behavior?**
Inbound denied, outbound allowed.

**Q7. Biggest SG mistake?**
Opening admin or DB ports (22, 3389, 1433) to `0.0.0.0/0`.
