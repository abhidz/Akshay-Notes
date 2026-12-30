# 2. ECS Building Blocks: Task Definition, Task, Service, Cluster

## Task Definition: the recipe
A JSON blueprint of *how to run your container*. Not running anything yet. (Class.)

```json
{
  "family": "orderservice",
  "cpu": "512",
  "memory": "1024",
  "networkMode": "awsvpc",
  "executionRoleArn": "...ecsTaskExecutionRole",
  "taskRoleArn": "...orderservice-task-role",
  "containerDefinitions": [{
    "name": "api",
    "image": "123456789.dkr.ecr.ap-south-1.amazonaws.com/orderservice:1.0",
    "portMappings": [{ "containerPort": 8080 }],
    "environment": [{ "name": "ASPNETCORE_ENVIRONMENT", "value": "Production" }]
  }]
}
```
The `image` line is the **only link between ECR and ECS**.

## Task: one running copy
Created from a Task Definition (object from a class). One or more containers.

## Service: keeps N tasks alive
A standalone task that crashes stays dead. A Service says "always keep 3 running":
- replaces crashed tasks
- spreads tasks across AZs
- registers tasks with the ALB automatically
- rolling deployments
- works with auto scaling

Web API -> **Service**. Batch job (nightly report) -> standalone **task**.

## Cluster: logical group
A named boundary (`ecommerce-prod`) holding services/tasks. With Fargate there are no servers inside; it is just grouping.

```
Cluster: ecommerce-prod
 |- Service: orderservice   (desired = 3)
 |     |- Task 1, Task 2, Task 3  (from TaskDef orderservice:5)
 |- Service: paymentservice (desired = 2)
```

## Two IAM roles (very common question)
| Role | Used by | Example |
|---|---|---|
| **Task Execution Role** | ECS itself, to *start* the task | Pull image from ECR, write logs to CloudWatch |
| **Task Role** | *Your .NET code* while running | Read S3, write DynamoDB, publish SQS |

Container version of day 1's "roles, not access keys": the SDK picks up the Task Role credentials automatically.

## Summary
| Term | One-liner |
|---|---|
| Task Definition | Recipe (image, CPU, RAM, port, roles) |
| Task | One running copy |
| Service | Keeps N tasks running, wires to ALB |
| Cluster | Named group of services |

---
# Interview Q&A

**Q1. Task Definition vs Task vs Service?**
Definition = blueprint, Task = one running instance, Service = keeps the desired number of tasks running and integrated with the ALB.

**Q2. Execution role vs Task role?**
Execution role is for ECS to pull the image and ship logs; task role is what your application code uses to call AWS services.

**Q3. The app crashes at 2 AM, what recovers it?**
The ECS Service notices running count < desired count and starts a replacement task.

**Q4. When a plain task instead of a Service?**
Run-to-completion jobs: batch, nightly report, migrations.

**Q5. Where do secrets/config go?**
Environment variables in the task definition for plain config; Secrets Manager / SSM referenced via `secrets` for sensitive values (covered on Day 9).
