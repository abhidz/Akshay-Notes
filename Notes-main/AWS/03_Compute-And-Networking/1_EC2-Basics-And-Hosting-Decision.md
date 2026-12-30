# 1. EC2 Basics and "Where do I host my app?"

## Problem
A .NET API needs a server. Buying hardware = weeks of waiting, fixed capacity, big upfront cost.

## What EC2 is
**EC2 (Elastic Compute Cloud)** = a virtual machine in minutes. Pick size, pay per second, delete when done. You manage OS + app (shared responsibility).

## What you choose
| Choice | Meaning | Example |
|---|---|---|
| AMI | Image: OS + preinstalled software | Amazon Linux 2023, Windows Server 2022 |
| Instance type | CPU / RAM | `t3.medium` (2 vCPU, 4 GB) |
| Storage | Disk (EBS) | 30 GB gp3 |
| Network + security | VPC/subnet, firewall rules, IAM role | next pieces |

Instance type name: `m5.large` = family `m` + generation `5` + size `large`.
| Family | Optimized for | Use |
|---|---|---|
| t | Burstable, cheap | Dev, low-traffic |
| m | General purpose | Most .NET APIs |
| c | CPU | Encoding, compute |
| r | Memory | Caches, in-memory DBs |

## Storage
- **EBS**: network disk, **persists** after stop, lives in **one AZ**; snapshots (stored in S3) for backup.
- **Instance store**: disk on the host, fast but **wiped on stop**. Temp data only.

## Pricing models
| Model | Idea | Discount | Use |
|---|---|---|---|
| On-Demand | Pay per second | 0% | Spiky/unknown load |
| Reserved / Savings Plans | 1-3 yr commit | up to ~70% | Steady baseline |
| Spot | Spare capacity; AWS can reclaim with 2 min notice | up to ~90% | Stateless batch/workers |

Pattern: Savings Plan baseline + On-Demand peaks + Spot for fault-tolerant workers.

## Facts
- Instances are **disposable** (replace, don't hand-fix).
- Public IP changes on stop/start -> Elastic IP, or better a load balancer in front.
- Use IAM role (instance profile), no keys.
- One instance = one AZ = single point of failure -> run many across AZs.

## EC2 vs container (not opposites)
- **EC2** = VM you manage. **Container** = packaging (Docker); it needs somewhere to run: **Fargate** (serverless, AWS manages machines) or **EC2** (you manage machines).
| App is | Can run on |
|---|---|
| Dockerized | ECS on Fargate, ECS on EC2, EKS, App Runner, Docker on an EC2 box |
| Not Dockerized | EC2 directly, Elastic Beanstalk, Lambda (with ASP.NET Core Lambda adapter) |
```
ECS Fargate: give AWS the container -> AWS runs it, no servers for you
ECS on EC2:  container runs on EC2 machines YOU patch/size/scale
```
Default: **Dockerize and use Fargate.** ECS-on-EC2 only for GPU / special hardware / OS control / cost at large steady scale.

## Hosting my stack (Angular + .NET 8 API + SQL Server)
| Piece | Host on | Why |
|---|---|---|
| Angular | S3 + CloudFront | Static files, cheap, global |
| .NET 8 API | ECS Fargate behind ALB | No OS patching, autoscale, multi-AZ, rolling deploys |
| SQL Server | RDS for SQL Server (Multi-AZ) | Backups, patching, failover managed |
```
User -> CloudFront -+- /      -> S3 (Angular build)
                    '- /api/* -> ALB -> Fargate tasks (AZ-a + AZ-b)
                                          |
                                          v
                               RDS SQL Server (Multi-AZ, private subnet)
```
EC2 only if: OS-level control, legacy non-containerizable software, huge steady workload that is cheaper, or SQL Server features RDS lacks (last resort).
API on Fargate (not Lambda) for steady REST traffic: long requests, no cold start, existing ASP.NET Core app runs as-is.

---
# Interview Q&A

**Q1. What is EC2, and when pick it over Lambda or containers?**
A VM where I control OS and runtime. For OS-level control, long-running/stateful workloads, special licensing. For a stateless API I choose containers or Lambda to manage less.

**Q2. How reduce EC2 cost?**
Savings Plans/Reserved for baseline, On-Demand for peaks, Spot for fault-tolerant work, right-sizing, auto scaling.

**Q3. EBS vs instance store?**
EBS persists independent of the instance (one AZ, snapshots). Instance store is host-local and lost on stop.

**Q4. Where would you host a .NET 8 API + Angular + SQL Server?**
Angular on S3+CloudFront, API as a container on ECS Fargate behind an ALB across two AZs, RDS SQL Server Multi-AZ in a private subnet. EC2 only when OS control or unsupported features require it.

**Q5. Can a container run on EC2?**
Yes. A container is packaging; it runs on Fargate, ECS-on-EC2, or EKS. Fargate removes server management so it is the default.

**Q6. Why is a single EC2 instance a risk?**
It lives in one AZ; if that AZ or the instance fails the app is down. Run several across AZs behind a load balancer with auto scaling.

**Q7. What is Spot and what must the workload tolerate?**
Spare capacity at up to ~90% off, reclaimable with 2 minutes' notice; workload must be stateless/interruptible.
