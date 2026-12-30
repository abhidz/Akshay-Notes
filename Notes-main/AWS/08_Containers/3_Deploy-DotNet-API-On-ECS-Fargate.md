# 3. Deploying a .NET API on ECS Fargate (end to end)

Interview question: "How do you deploy a .NET API as a container?"

## The 7 steps
```
1. Dockerfile          -> build the image
2. Create ECR repo     -> storage
3. Push image to ECR   -> docker push
4. Task Definition     -> image, CPU, RAM, port, roles
5. Cluster + Service   -> "run 3 tasks in private subnets"
6. ALB + Target Group  -> public entry, health checks
7. Auto Scaling        -> add/remove tasks on load
```

## ECR push
```bash
aws ecr create-repository --repository-name orderservice

aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin 123456789.dkr.ecr.ap-south-1.amazonaws.com

docker build -t orderservice:1.0 .
docker tag orderservice:1.0 123456789.dkr.ecr.ap-south-1.amazonaws.com/orderservice:1.0
docker push 123456789.dkr.ecr.ap-south-1.amazonaws.com/orderservice:1.0
```
Tag with a **version or git SHA**, not only `latest` (know what runs, enable rollback).

## Service settings
- Launch type: Fargate, desired count 3
- Subnets: **private**, 2 AZs
- Security group: port 8080 **only from the ALB's security group**
- Attached to the ALB target group

## ALB
Public subnets, listener 443 -> Target Group, target type **`ip`** (required for Fargate, because each task gets its own ENI/IP; `instance` type is for EC2), health check `/health`.

## Auto Scaling
Application Auto Scaling target tracking, e.g. average CPU ~60%, min 2, max 10.

## Traffic picture
```
User -> Route 53 -> ALB (public subnets, 2 AZs)
                      |
                      v
           Fargate tasks (private subnets, 2 AZs)
                      |- RDS / DynamoDB (private)
                      |- ECR / S3 / CloudWatch (NAT Gateway or VPC endpoints)
```
Tasks in a private subnet must still **pull from ECR**: needs a NAT Gateway or VPC endpoints. Missing -> "cannot pull image" / task fails to start.

## .NET specifics
- Listen on `0.0.0.0:8080` (.NET 8 images default to 8080).
- Health endpoint:
```csharp
builder.Services.AddHealthChecks();
app.MapHealthChecks("/health");
```
- Log to **stdout**; the `awslogs` driver ships it to CloudWatch.
- **Stateless**: no local files or in-memory sessions (tasks come and go). Use Redis/DynamoDB.

## Rolling deployment
Push `orderservice:1.1` -> new Task Definition revision -> update service. ECS starts new tasks, waits for ALB health checks, then drains and stops old ones. No downtime. **Deployment circuit breaker** rolls back automatically if new tasks keep failing.

## Who does this in real life
Usually platform/DevOps/CloudOps sets up infra (IaC, pipelines). A .NET dev owns the Dockerfile, health endpoint, config, stdout logging, statelessness and graceful shutdown, and should be able to explain the whole flow (architect-track interviews expect it).

## 30-second answer
"I build a multi-stage Docker image of the .NET API and push it to ECR tagged with the git SHA. A Task Definition references the image with CPU, memory and a task role. An ECS Service runs it on Fargate in private subnets across two AZs, behind an ALB with a /health check and CPU-based auto scaling. CI/CD registers a new task definition revision and ECS does a rolling deploy with automatic rollback."

---
# Interview Q&A

**Q1. Walk me through deploying a .NET API on AWS containers.**
Use the 30-second answer above.

**Q2. Why target type `ip` for Fargate?**
Fargate tasks use `awsvpc` networking: each task has its own ENI and private IP, so the ALB registers IPs, not instances.

**Q3. Tasks in private subnets fail with "cannot pull image". Why?**
No route to ECR: add a NAT Gateway or VPC endpoints (ecr.api, ecr.dkr, S3 gateway endpoint, logs).

**Q4. How do you get zero-downtime deploys?**
ECS rolling update: new tasks must pass ALB health checks before old ones drain; circuit breaker rolls back on failure.

**Q5. Why not tag only `latest`?**
Not traceable and no reliable rollback. Use version or git SHA tags.

**Q6. What must a containerized .NET API do to scale horizontally?**
Be stateless, expose a health endpoint, log to stdout, handle SIGTERM gracefully.
