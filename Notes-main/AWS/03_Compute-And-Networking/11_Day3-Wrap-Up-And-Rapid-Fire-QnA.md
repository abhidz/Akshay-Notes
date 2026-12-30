# 11. Day 3 Wrap-Up: Compute and Networking

## Complete picture for Angular + .NET 8 API + SQL Server
```
                         Users
                           |
                      Route 53 (DNS)
                           |
                  CloudFront (+ WAF, HTTPS)
                   |                    |
            / (Angular)            /api/*
                   |                    |
        S3 (private, OAC)               v
                                 Internet Gateway
                                         |
 +-------------------- VPC 10.0.0.0/16 --+-----------------------+
 | PUBLIC subnets (AZ-a, AZ-b)                                    |
 |   ALB [sg-alb: 443 from internet]       NAT-A, NAT-B           |
 |                 |                            ^                  |
 | PRIVATE subnets (AZ-a, AZ-b)                 | 0.0.0.0/0 -> NAT |
 |   .NET API on Fargate ----------------------+   (Stripe etc.)   |
 |   [sg-api: 8080 from sg-alb]                                    |
 |   Auto Scaling: min 2, max 20, target CPU 60%                   |
 |                 |                    |                          |
 | PRIVATE-DATA subnets (AZ-a, AZ-b)                               |
 |   RDS SQL Server Multi-AZ    ElastiCache Redis                  |
 |   [sg-db: 1433 from sg-api]  [sg-redis: 6379 from sg-api]       |
 +-----------------------------------------------------------------+
```

## One-line recap
| Piece | Remember |
|---|---|
| EC2 / hosting | Containers on Fargate by default; EC2 only for OS control |
| VPC | Private network, regional, closed by default |
| CIDR | `/16` = first 2 blocks frozen; `0.0.0.0/0` = everything |
| Subnet | IP slice in exactly one AZ |
| Route table | "destination -> target"; the `0.0.0.0/0` row decides subnet type |
| Internet Gateway | Two-way door; public = route + public IP + SG allows |
| Private subnet | Hidden; reached via the load balancer |
| NAT Gateway | Outbound-only for private; in a public subnet; one per AZ |
| Security group | Stateful allow-only per resource; chain SG to SG |
| NACL | Stateless subnet firewall; can deny |
| ALB | Layer 7, health checks, TLS termination, path routing |
| Auto Scaling | Stateless, min 2 across AZs, target tracking, watch the DB |

## Rapid-fire Q&A
1. **Region vs AZ vs VPC vs subnet?** Region = geographic area; AZ = data centers in it; VPC = my private network in one region spanning its AZs; subnet = IP slice in one AZ.
2. **What makes a subnet public?** `0.0.0.0/0 -> IGW` route; plus public IP and permitting SG for reachability.
3. **Where do ALB, API, DB go?** ALB public subnets; API private; DB isolated private-data.
4. **How do users reach a private API?** Public ALB forwards to the API's private IP over the local route.
5. **How does a private API call Stripe?** NAT Gateway in a public subnet; private route table `0.0.0.0/0 -> NAT`; NAT's subnet routes to the IGW.
6. **Why can't the internet get in through NAT?** It passes only replies to connections started from inside.
7. **Why one NAT per AZ?** Resilience and avoiding cross-AZ charges.
8. **SG vs NACL?** SG: per resource, allow-only, stateful. NACL: per subnet, allow/deny, stateless, ordered.
9. **Only the API reaches the DB?** DB SG allows 1433 from the API's SG.
10. **ALB vs NLB?** ALB: L7, HTTP routing, WAF. NLB: L4, extreme speed, static IPs.
11. **How does ALB remove a crashed server?** Failed health checks take it out of rotation.
12. **Why does the API see the ALB's IP?** Proxy; read `X-Forwarded-For` via `UseForwardedHeaders`.
13. **Auto Scaling policy types?** Target tracking, step, scheduled.
14. **Prerequisite to scale out?** Stateless: sessions Redis, files S3, data DB. No sticky sessions.
15. **HA vs DR?** HA = survive small failures automatically (multi-AZ); DR = recover from big failures (region) with RTO/RPO.
16. **API can't reach the internet?** Private route to NAT; NAT in public subnet with IGW route; outbound 443 on SG.
17. **Scaling the API made the site slower?** DB bottleneck: pooling, replicas, cache, RDS Proxy.

## Design-question order
> "Design hosting for a .NET API + Angular + SQL Server on AWS."

Edge (CloudFront, S3 Angular, WAF) -> entry (ALB, public subnets, ACM) -> compute (Fargate private, auto scaling, stateless) -> data (RDS Multi-AZ, Redis, private-data subnets) -> outbound (NAT per AZ) -> security (SG chaining, IAM roles, Secrets Manager) -> resilience (2 AZs, health checks, backups, DR plan).
