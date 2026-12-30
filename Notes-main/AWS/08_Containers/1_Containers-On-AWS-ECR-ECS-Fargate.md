# 1. Containers on AWS: ECR, ECS, Fargate

## Problem
.NET 8 `OrderService` on plain EC2: install the runtime on every server, copy files, patch the OS, and "works on my machine" differences between dev/test/prod.

## Solution: a container image
An image packages **app + .NET runtime + dependencies + minimal OS layer**. It runs the same on a laptop, test and prod. Built from a `Dockerfile` (pure .NET/Docker, no AWS inside it).

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

## The three services (separate services, not inside each other)
| Service | Question it answers | Think of it as |
|---|---|---|
| **ECR** | Where is the image **stored**? | Private Docker Hub inside AWS. Not related to EC2 |
| **ECS** | What runs, how many, restart on failure? | The **manager / orchestrator** (brain) |
| **Fargate** | Which machine (CPU + RAM) runs it? | Serverless **compute** (muscle) |

"Compute" = the CPU and RAM your app runs on.

## ECS is the orchestrator, Fargate is a compute option
ECS can run containers on:
- **EC2 launch type:** you manage the server fleet.
- **Fargate launch type:** no servers; you say "3 copies, 0.5 vCPU, 1 GB each".

So **ECS vs Fargate is not a real comparison**. The real one is *ECS on EC2* vs *ECS on Fargate*.

## Where AWS appears in the flow
```
1. Dockerfile -> docker build -> image (laptop)      [Docker/.NET only]
2. image -> docker push -> ECR                        [first AWS step]
3. Task Definition: "run image X" -> ECS runs it on Fargate
```
The same image runs on ECS, Kubernetes, Azure, or a laptop. That portability is the point.

## Fargate vs EC2 launch type
| | Fargate | EC2 launch type |
|---|---|---|
| Servers to patch | None | You |
| Scaling | Easy | You scale the fleet too |
| Cost | Slightly higher per vCPU | Cheaper at steady high load |
| Control | Less (no SSH to host, no custom OS) | Full |

## Restaurant analogy
ECR = recipe book, ECS = manager ("keep 3 plates going"), Fargate = rented kitchen, EC2 = your own kitchen.

---
# Interview Q&A

**Q1. ECR vs ECS vs Fargate?**
ECR stores images, ECS orchestrates (what runs, how many, restarts), Fargate supplies serverless compute for ECS.

**Q2. ECS vs Fargate?**
Not alternatives. ECS is the orchestrator; Fargate is a compute option for it. The real choice is ECS on EC2 vs ECS on Fargate.

**Q3. Does ECR need EC2?**
No. It is only image storage.

**Q4. Why Fargate over EC2 launch type?**
No server patching or fleet management. Trade-off: a bit higher unit cost and less control; EC2 is cheaper at steady high load.

**Q5. One-liner for deploying a .NET API on AWS?**
"Package it as a Docker image, push to ECR, run on ECS Fargate behind an ALB: containers without managing servers."
