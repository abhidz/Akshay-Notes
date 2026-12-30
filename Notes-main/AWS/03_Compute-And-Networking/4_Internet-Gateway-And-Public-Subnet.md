# 4. Internet Gateway (IGW) and what "public" means

## Problem
VPC is a walled society with private addresses (`10.0.1.5`) that the internet knows nothing about. Users can't reach your load balancer and it can't reply. You need **one door in the wall**.

## What it is
**Internet Gateway** = the VPC's **two-way door** to the internet.
```
Internet <------> [ Internet Gateway ] <------> Your VPC
```
- One IGW per VPC, free, scales and is highly available automatically.
- Two steps: **create** it, then **attach** it to the VPC.

## The IGW alone does nothing: 3 requirements
| # | Requirement | Why |
|---|---|---|
| 1 | Subnet route table has `0.0.0.0/0 -> IGW` | Gives the path in both directions (the reply needs a way back too) |
| 2 | Resource has a **public IP** | Address the internet can dial; IGW translates public <-> private |
| 3 | **Security group** allows the traffic | Firewall; default blocks all inbound |

Analogies:
- Private IP = office desk extension `205` (works inside only). Public IP = company phone number (anyone can dial).
- Phone call: no public IP = you don't have their number; no route = the line is cut; security group = their phone is on "do not disturb".
- Courier: road to society (route) + your flat's address is known (public IP) + guard lets courier in (security group).

| What exists | Result |
|---|---|
| Route only | Nobody has an address, guard blocks |
| Route + public IP, SG blocks | Unreachable |
| Route + public IP + SG allows | Reachable from the internet and can reach out |
| Public IP, **no route row** | Not reachable: a call needs a reply path, so it never connects |

## Definition
> **A public subnet = a subnet whose route table has `0.0.0.0/0 -> Internet Gateway`.** The name is irrelevant.
```
Public subnet route table
10.0.0.0/16   local
0.0.0.0/0     igw-123      <- makes it public
```
A resource in a public subnet **without a public IP** can neither be reached nor call out.

## One request walkthrough
Load balancer: public IP `13.233.5.9`, private IP `10.0.1.20`.
```
1. Browser -> 13.233.5.9
2. IGW translates to 10.0.1.20
3. Delivered to the load balancer
4. LB replies -> route 0.0.0.0/0 -> IGW -> back to user
```

## Who starts the call? (the key idea)
| Kind | Who starts | Example |
|---|---|---|
| Inbound | An outsider, toward you | Customer opens your site |
| Outbound | You, toward the outside | API calls Stripe |
(Replies come back automatically and are not separate calls.)

| Situation | Outsider can start call to you | You can start call out |
|---|---|---|
| Public subnet (IGW) + public IP | Yes | Yes |
| Private subnet + NAT | No | Yes |
| Private subnet, no row | No | No |

---
# Interview Q&A

**Q1. What is an Internet Gateway?**
A horizontally scaled, HA VPC component that allows two-way communication between the VPC and the internet, and does NAT for instances with public IPs.

**Q2. What makes a subnet public?**
A route `0.0.0.0/0 -> IGW` in its route table. (Resources also need a public IP and a permitting security group to be reachable.)

**Q3. Created and attached an IGW but nothing is reachable. Why?**
Route tables not updated, or resource has no public IP, or security group blocks.

**Q4. Can a resource with a public IP be reached if its subnet has no IGW route?**
No. There's no path for the call or its reply.

**Q5. Does the IGW cost money?**
No. Data transfer out is charged, the gateway isn't.

**Q6. Which resources should live in a public subnet?**
Only what must face the internet: load balancers and NAT gateways.
