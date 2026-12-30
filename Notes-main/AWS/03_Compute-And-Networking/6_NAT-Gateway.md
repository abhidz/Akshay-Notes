# 6. NAT Gateway

## Problem
API in a private subnet is safe but **cannot start calls to the outside**: Stripe, OS/package updates, third-party email/SMS APIs all time out.
Need: **private resources can call out, nobody can call in.**

## What it is
**NAT Gateway** = managed component giving private resources an **outbound-only** path to the internet. NAT = Network Address Translation: swaps private IP for a public one on the way out and back on the reply (same as a home Wi-Fi router).

## Wiring
```
                         Internet
                            ^
                    Internet Gateway
                            ^
+---------------------------+--------------+
| PUBLIC subnet                             |
|   NAT Gateway (public Elastic IP)         |
+---------------------------^---------------+
                            | route: 0.0.0.0/0 -> NAT
+---------------------------+---------------+
| PRIVATE subnet                            |
|   .NET API 10.0.11.5 (no public IP)       |
+-------------------------------------------+
```
```
Private subnet route table:      Public subnet route table:
  10.0.0.0/16   local              10.0.0.0/16   local
  0.0.0.0/0     NAT Gateway        0.0.0.0/0     Internet Gateway
```
**NAT sits in a public subnet** because it needs a public IP and a route to the IGW to reach the internet. The private API borrows its public identity.

## One call: API -> Stripe
```
1. API (10.0.11.5) -> Stripe (54.23.9.1)
2. Private route table: 0.0.0.0/0 -> NAT Gateway
3. NAT replaces sender 10.0.11.5 with its public IP 13.233.1.1, remembers "reply belongs to 10.0.11.5"
4. NAT -> IGW -> Stripe
5. Stripe replies to 13.233.1.1 (never sees 10.0.11.5)
6. NAT matches the reply, translates back, delivers to 10.0.11.5
```

## Why nobody can call in
A stranger's packet to the NAT: NAT checks "did a private resource start this conversation?" No -> dropped. NAT only passes **replies to calls started inside**.

## Production facts
| Topic | Detail |
|---|---|
| Cost | Not free: ~$0.045/hour (~$32/month) per NAT + ~$0.045/GB processed. Common bill surprise |
| One per AZ | NAT lives in one AZ; if it fails, private subnets routing through it lose outbound. Prod = one NAT per AZ, each AZ's private route table points to its own NAT |
| Static outbound IP | NAT's Elastic IP is what the world sees; give it to partners for allowlisting |
| Managed | AWS scales and patches it |
| Cost saver | **VPC Gateway Endpoint** (free) for S3 / DynamoDB so that traffic skips the NAT; **Interface endpoints** for other AWS services (small cost) |
| Alternative | NAT instance (own EC2) is legacy; say "NAT Gateway" |

## Code change for Stripe
None. Normal `HttpClient` to `https://api.stripe.com`. Network steps only:
1. Create NAT Gateway in a public subnet (one per AZ).
2. Private route table: `0.0.0.0/0 -> NAT`.
3. API security group allows outbound 443 (default).
Store the Stripe key in Secrets Manager.

---
# Interview Q&A

**Q1. What is a NAT Gateway and why do you need it?**
A managed gateway in a public subnet that lets resources in private subnets initiate outbound internet connections (third-party APIs, updates) while blocking inbound connections from the internet.

**Q2. Why does the NAT sit in a public subnet?**
It needs a public (Elastic) IP and a route to the Internet Gateway to reach the internet.

**Q3. Private API calls to Stripe time out. What do you check?**
Private route table has `0.0.0.0/0 -> NAT`; NAT is in a public subnet whose route table points to the IGW; API security group allows outbound 443.

**Q4. Why one NAT per AZ?**
Resilience (AZ failure doesn't remove outbound for the other AZ) and avoiding cross-AZ data charges.

**Q5. How do you cut NAT cost?**
VPC endpoints for S3/DynamoDB (gateway endpoints are free), keep chatty AWS traffic off the NAT, avoid cross-AZ NAT traffic, and consider whether dev environments need a single NAT.

**Q6. Which IP does Stripe see?**
The NAT Gateway's Elastic IP, useful for IP allowlisting.

**Q7. NAT Gateway vs Internet Gateway?**
IGW is the two-way door for public resources with public IPs. NAT is outbound-only for private resources and itself uses the IGW.
