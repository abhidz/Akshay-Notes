# 5. Private Subnets

## Problem
API and DB in a public subnet with public IPs = the whole internet can try to connect. Bots scan public IPs constantly; one weak password or missed patch = breach. Most real breaches are a DB or admin service exposed by mistake.

## Idea
Put everything that doesn't need to be reached from the internet in a **private subnet**:
```
Private subnet = no route to an Internet Gateway
              = no public IPs
              = nobody outside can start a call to it
```

## How do users reach the API? Through the load balancer
```
        Internet
           |
   Internet Gateway
           |
+----------v-----------------------------------+
| PUBLIC subnet:  Load Balancer (public IP)    |
+----------+-----------------------------------+
           | forwards to PRIVATE IP (route: local)
+----------v-----------------------------------+
| PRIVATE subnet: .NET API (10.0.11.5)         |
+----------+-----------------------------------+
           | route: local
+----------v-----------------------------------+
| PRIVATE subnet: SQL Server (10.0.12.8)       |
+----------------------------------------------+
```
Per request:
1. Browser calls the LB's public IP.
2. LB (inside the VPC) forwards to the API's private IP via `10.0.0.0/16 -> local`. No gate involved.
3. API queries DB at its private IP, again `local`.
4. Response returns the same way.

Only the load balancer faces the internet.

## Route tables
```
Public subnet:                      Private subnet (DB):
  10.0.0.0/16   local                 10.0.0.0/16   local   (nothing else)
  0.0.0.0/0     Internet Gateway
```

## Placement
| Resource | Subnet | Public IP |
|---|---|---|
| Load balancer | Public (AZ-a and AZ-b) | Yes |
| .NET API containers | Private (outbound via NAT) | No |
| RDS SQL Server | Private, no outbound row | No |
| Redis | Private | No |
Many teams use 3 tiers: public (LB), private-app (API), private-data (DB).

Answers to placement check: LB = public (in and out); API calling Stripe = private + NAT (out only); DB = private no row (nothing in or out).

## Side effect
Private resources have **no way out**: API can't call Stripe, download updates or send external email. Fix = **NAT Gateway** (next note).

---
# Interview Q&A

**Q1. Why put the API and DB in private subnets?**
Reduces attack surface: no public IP and no route from the internet, so they can't be reached directly. Only the load balancer is exposed.

**Q2. How do users reach an API in a private subnet?**
Via an internet-facing load balancer in a public subnet that forwards to the API's private IP over the VPC's local route.

**Q3. Can the API reach a DB in a private subnet with no `0.0.0.0/0` row?**
Yes. The `local` route covers all traffic inside the VPC CIDR.

**Q4. What's a 3-tier subnet design?**
Public tier (load balancer, NAT), private application tier (API), private data tier (DB, cache), each with its own route table and security rules.

**Q5. What problem do private subnets create?**
No outbound internet (third-party APIs, updates); solved with a NAT Gateway or VPC endpoints.
