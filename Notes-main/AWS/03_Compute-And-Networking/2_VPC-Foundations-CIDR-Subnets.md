# 2. VPC Foundations: VPC, CIDR, Subnets

(Series: VPC -> CIDR -> Subnets -> Route table -> Internet Gateway/public -> private -> NAT -> all together + Stripe. Later parts are added in the next notes.)

## A. What is a VPC?
**Problem:** AWS is a huge shared data center. You need your own fenced-off network where only your resources live and **you** decide who gets in/out.

**Analogy:** AWS = big city. **VPC = your gated society**: boundary wall, your own street numbering (IPs), gates only where you build them.

A **VPC (Virtual Private Cloud)** = your private network in AWS. You choose:
| Choice | Example |
|---|---|
| Region | `ap-south-1` (a VPC lives in exactly one region) |
| IP range (CIDR) | `10.0.0.0/16` |

Facts:
- `10.x.x.x` addresses are **private**, unreachable from the internet.
- A new VPC is **closed by default**: no door to the internet until you add one.
- A VPC **spans all AZs** of its region.
- Many VPCs are allowed (typically separate dev / test / prod).
- VPC itself is free (NAT Gateway etc. cost).
- Inside: API containers, RDS, Redis, load balancer; they talk using private IPs.

## B. IP and CIDR
IP address = 4 blocks (each 0-255): `10 . 0 . 5 . 7`, getting more specific left to right.

**CIDR** = pattern for a group of addresses. `/N` = how many **bits** are frozen (8 bits per block). Frozen blocks must match; free blocks can be anything.
| CIDR | Frozen | Free | Addresses |
|---|---|---|---|
| `/8` | 1 block | 3 | 16.7 M |
| `/16` | 2 blocks (`10.0.`) | 2 | 65,536 |
| `/24` | 3 blocks (`10.0.3.`) | 1 | 256 |
| `/0` | none | all | **every IP in the world** |

Bigger number after slash = **smaller** network.

Matching examples against `10.0.0.0/16` (first two blocks must be `10.0`):
| Address | Match? |
|---|---|
| `10.0.5.7` | Yes |
| `10.0.200.99` | Yes |
| `10.1.5.7` | No (second block 1) |
| `54.23.9.1` (Stripe) | No |

`10.0.11.5` vs `10.0.1.0/24`: **No** (third block 11 != 1).

How to compute what IP a resource gets: **copy the frozen blocks, the free block varies.** `10.0.3.0/24` -> `10.0.3.anything`.

**Most specific pattern wins** (largest number after slash). Stripe `54.23.9.1` matches only `0.0.0.0/0`; `10.0.5.7` matches both `10.0.0.0/16` and `0.0.0.0/0`, so `/16` wins. This is exactly how route tables decide.

Planning: use `10.x.x.x`; VPC `/16` + subnets `/24` is a safe default; don't overlap ranges between VPCs you may connect later.

## C. Subnets
**Problem:** need to spread across AZs (survive a data center failure) and separate kinds of resources.

A **subnet** = a slice of the VPC range, living in **exactly one AZ**.
```
VPC 10.0.0.0/16 (ap-south-1)
 |- AZ ap-south-1a -> Subnet-1 10.0.1.0/24
 '- AZ ap-south-1b -> Subnet-2 10.0.2.0/24
```
Choose when creating: the **AZ** and the **CIDR slice**.

| | Lives in |
|---|---|
| VPC | whole region (all AZs) |
| Subnet | **one** AZ only (permanent) |

**Multi-AZ comes from subnets in different AZs**, not from the VPC.

Resources are launched **into a subnet** and get a private IP from its range:
```
Subnet-1 (AZ-a, 10.0.1.0/24): API container -> 10.0.1.23
Subnet-2 (AZ-b, 10.0.2.0/24): API container -> 10.0.2.41
```
AZ-a fails -> Subnet-2 keeps running.

Typical layout (2 AZs x public + private = 4 subnets):
```
VPC 10.0.0.0/16
 |- AZ-a: public-a 10.0.1.0/24 (load balancer) | private-a 10.0.11.0/24 (API, DB)
 '- AZ-b: public-b 10.0.2.0/24 (load balancer) | private-b 10.0.12.0/24 (API, DB)
```
**The names "public/private" mean nothing yet**: all subnets start identical. They become public/private only through the **route table** and a **gate**.

Rules: ranges can't overlap and must fit inside the VPC; AWS reserves 5 IPs per subnet (`.0` network, `.1` router, `.2` DNS, `.3` future, last = broadcast) so `/24` = **251 usable** (`.4` to `.254`); each container/instance uses one IP, so tiny subnets (e.g. `/28`) run out fast.

---
# Interview Q&A

**Q1. What is a VPC?**
My own logically isolated private network inside AWS, in one region, spanning all its AZs, with a CIDR range I choose. Closed by default until I add gateways and routes.

**Q2. Is a VPC regional or zonal? And a subnet?**
VPC is regional. A subnet belongs to exactly one AZ.

**Q3. How do you get Multi-AZ in a VPC?**
Create subnets in at least two AZs and place resources (API tasks, RDS standby, load balancer) across them.

**Q4. What does `10.0.0.0/16` mean?**
The first 16 bits (`10.0`) are fixed; the remaining 16 bits vary: 65,536 addresses.

**Q5. How many usable IPs in a `/24` subnet in AWS?**
256 minus 5 reserved = 251.

**Q6. What does `0.0.0.0/0` mean?**
Every IPv4 address ("anywhere"); used in route tables as the default route.

**Q7. Why must VPC CIDRs not overlap?**
You cannot peer/connect VPCs (or a VPC and on-prem network) with overlapping ranges.

**Q8. Is a subnet called "public" automatically public?**
No. Public vs private is decided by its route table (route to an Internet Gateway), not by the name.
