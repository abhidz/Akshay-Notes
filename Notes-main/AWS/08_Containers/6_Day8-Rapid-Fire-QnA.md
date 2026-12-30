# 6. Day 8 Rapid-Fire Q&A (Containers)

Answer aloud first, then check.

**1. ECR vs ECS vs Fargate?**
ECR stores images. ECS orchestrates (what runs, how many, restarts). Fargate is the serverless compute underneath.

**2. ECS vs Fargate?**
Not alternatives. Fargate is a compute option for ECS. The real choice is ECS on EC2 vs ECS on Fargate.

**3. Task Definition vs Task vs Service?**
Definition = blueprint. Task = one running copy. Service = keeps N tasks alive and wires them to the ALB.

**4. Execution role vs Task role?**
Execution role: ECS pulls from ECR and writes logs. Task role: your .NET code calls S3, DynamoDB, SQS.

**5. How do you deploy a .NET API as a container?**
Multi-stage Dockerfile, push to ECR (git SHA tag), Task Definition, ECS Service on Fargate in private subnets behind an ALB with `/health`, auto scaling, rolling deploy with circuit-breaker rollback.

**6. Why target type `ip` on the ALB?**
Fargate tasks get their own ENI and IP (`awsvpc` networking).

**7. Tasks in a private subnet can't pull the image. Why?**
No route to ECR. Add a NAT Gateway or VPC endpoints.

**8. ECS vs EKS?**
ECS: simpler, AWS-only. EKS: managed Kubernetes, portable, bigger ecosystem, costlier (~$73/month per cluster) and harder to learn.

**9. ECS vs EKS terms?**
Pod = task. Deployment = service. Node = EC2 machine. IRSA = task role.

**10. ECS vs EKS vs Lambda vs EC2: when each?**
Lambda: short, event-driven, spiky. ECS Fargate: default for APIs. EKS: when Kubernetes is needed. EC2: OS control, GPU, cheapest steady load.

**11. How do you get zero-downtime deploys?**
Rolling update: new tasks pass health checks before old ones drain; failure triggers automatic rollback.

**12. What must a containerized .NET app do to scale?**
Be stateless, expose a health endpoint, log to stdout, handle SIGTERM gracefully.

**13. Why not tag images only `latest`?**
Not traceable and rollback is unreliable. Use a version or git SHA.

**14. Fargate vs Lambda for a 2-hour job?**
Fargate. Lambda stops at 15 minutes.

**15. Pod gets OOMKilled. What happened?**
It exceeded its memory limit. Raise the limit or fix the memory usage.

## Day 8 one-page summary
```
Dockerfile -> image -> ECR
ECS (manager) + Fargate (compute) = run N tasks in private subnets behind an ALB
Task Definition (recipe) -> Task (copy) -> Service (keep N alive) -> Cluster (group)
Execution role = start the task; Task role = your code's AWS access
EKS = same ideas in Kubernetes terms (Pod, Deployment, Node, IRSA)
Default: ECS Fargate for APIs, Lambda for events, EKS if K8s needed, EC2 for control
```
