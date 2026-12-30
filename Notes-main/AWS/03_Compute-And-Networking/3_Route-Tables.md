# 3. Route Tables

## Problem
Subnets are only slices of addresses. When a resource sends a packet, **who decides where it goes**: inside the VPC, to the internet, or nowhere?

("Packet" = the network word for a message. An API call or DB call is split into packets, and each is routed.)

## What it is
A **route table** = a list of rules: **"traffic going to this destination -> send it to this target."** Every subnet is attached to exactly one route table (many subnets may share one).

## The default row (every VPC)
```
Destination     Target
10.0.0.0/16     local
```
"Anything going to `10.0.x.x` -> deliver inside the VPC." Automatic, cannot be deleted. This is why API `10.0.11.5` reaches DB `10.0.12.8`.

## How the router decides
1. Look at the destination IP.
2. Find every row whose CIDR pattern matches.
3. Pick the **most specific** match (largest number after the slash) and send to its target.

## Examples
**API -> DB** (only the local row):
```
10.0.12.8 matches 10.0.0.0/16 -> local -> delivered inside VPC
```
**API -> Stripe, only the local row:**
```
54.23.9.1 does not match 10.0.0.0/16, no other row -> dropped -> call times out
```
No row for outside addresses = nowhere to go. This is what "private" really means.

**With a default route added:**
```
10.0.0.0/16   local
0.0.0.0/0     <target>

10.0.12.8   matches /16 and /0 -> most specific = /16 -> local
54.23.9.1   matches only /0    -> the target
```

## The target of `0.0.0.0/0` decides the subnet type
| Row | Subnet type | Outsider can start a call to you (in) | You can start a call out |
|---|---|---|---|
| `0.0.0.0/0 -> Internet Gateway` (+ public IP) | **Public** | Yes | Yes |
| `0.0.0.0/0 -> NAT Gateway` | **Private with outbound internet** | No | Yes |
| no `0.0.0.0/0` row | **Fully private** | No | No |

A subnet's type is **not a label** you choose; it comes from its route table.

## Facts
- Route table only decides **direction**. It does not allow/block ports (security groups do).
- Common design: one table for all public subnets, one for private subnets.
- A subnet without an explicit table uses the VPC's **main** route table.

---
# Interview Q&A

**Q1. What is a route table?**
A set of rules attached to subnets that says which target (local, IGW, NAT, peering, endpoint) traffic for a destination CIDR goes to.

**Q2. What is the `local` route?**
The automatic route for the VPC CIDR that lets all resources in the VPC talk to each other privately. It can't be removed.

**Q3. Two routes match; which wins?**
The most specific (longest prefix). `10.0.0.0/16` beats `0.0.0.0/0` for `10.0.5.7`.

**Q4. How do you tell public from private subnet?**
By its route table: public has `0.0.0.0/0 -> Internet Gateway`.

**Q5. Does a route table block ports?**
No. It only chooses the path. Security groups / NACLs allow or block traffic.

**Q6. API times out calling Stripe from a private subnet. First check?**
The subnet's route table: is there a `0.0.0.0/0` row to a NAT Gateway?
