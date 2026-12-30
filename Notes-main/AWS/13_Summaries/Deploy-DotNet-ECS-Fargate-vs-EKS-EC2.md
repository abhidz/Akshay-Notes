# Deploying a .NET API: ECS + Fargate vs EKS + EC2 Nodes

Both run the **same Docker image**. The difference is who runs the containers and who manages the machines.

| | ECS + Fargate | EKS + EC2 nodes |
|---|---|---|
| Orchestrator | ECS (AWS's own) | Kubernetes |
| Machines | AWS manages them | EC2 nodes in your account (you patch and size them; managed node groups help) |
| Config files | Task definition (JSON) | YAML manifests / Helm |
| Common use | New AWS apps, small and medium teams | Larger companies already on Kubernetes |

## Contents

1. [The .NET part (same for both)](#1-the-net-part-same-for-both)
2. [Way 1: ECS + Fargate](#2-way-1-ecs--fargate)
3. [Way 2: EKS + EC2 nodes](#3-way-2-eks--ec2-nodes)
4. [CI/CD for both](#4-cicd-for-both)
5. [Best practices checklist](#5-best-practices-checklist)
6. [How to decide](#6-how-to-decide)
7. [Interview Q&A](#7-interview-qa)

---

## 1. The .NET part (same for both)

Get this right and the app runs on either platform.

### Program.cs

```csharp
// Packages: Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
//           Amazon.Extensions.Configuration.SystemsManager
var builder = WebApplication.CreateBuilder(args);

// Config and secrets from AWS (not on your laptop)
if (!builder.Environment.IsDevelopment())
    builder.Configuration.AddSystemsManager($"/shop/{builder.Environment.EnvironmentName}/");

// JSON logs to stdout
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole(o => o.IncludeScopes = true);

builder.Services.AddDbContext<ShopDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("Default"),
        sql => sql.EnableRetryOnFailure()));

builder.Services.AddHealthChecks()
    .AddDbContextCheck<ShopDbContext>(tags: ["ready"]);

// Time to finish in-flight requests after SIGTERM
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));

var app = builder.Build();

// live = "is the process working?"  (no dependencies)
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });
// ready = "can it serve traffic?"   (includes the database)
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = c => c.Tags.Contains("ready")
});

app.Run();
```

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["Orders.Api/Orders.Api.csproj", "Orders.Api/"]
RUN dotnet restore "Orders.Api/Orders.Api.csproj"
COPY . .
RUN dotnet publish "Orders.Api/Orders.Api.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "Orders.Api.dll"]
```

### Push to ECR

```bash
ACCOUNT=123456789012
REGION=ap-south-1
REPO=$ACCOUNT.dkr.ecr.$REGION.amazonaws.com/orders-api

aws ecr create-repository --repository-name orders-api --image-tag-mutability IMMUTABLE
aws ecr get-login-password --region $REGION |
  docker login --username AWS --password-stdin $ACCOUNT.dkr.ecr.$REGION.amazonaws.com

docker build -t $REPO:1.4.0 .
docker push $REPO:1.4.0
```

---

## 2. Way 1: ECS + Fargate

### Architecture

```
User → Route 53 → ALB (public subnets, 2 AZs)
                    │
                    ▼
        ECS Service: 2+ Fargate tasks (private subnets, 2 AZs)
                    │
                    ├──→ RDS SQL Server
                    └──→ ECR, CloudWatch, Parameter Store (NAT or VPC endpoints)
```

### Words to know

| Term | Meaning | Think of it as |
|---|---|---|
| Cluster | Group for your services | A folder |
| Task definition | Image, CPU, memory, port, roles (versioned) | A recipe |
| Task | One running copy | A running instance |
| Service | Keeps N tasks running, does deployments | A supervisor |

### Steps

1. Push the image to ECR.
2. Create two **IAM roles**.
3. Register a **task definition**.
4. Create an **ALB** and a target group (type `ip`).
5. Create a **cluster** and a **service**.
6. Add **auto scaling**.

### Two IAM roles (very common question)

| Role | Used by | For |
|---|---|---|
| **Execution role** | ECS itself | Pull the image, write logs, inject `secrets` |
| **Task role** | Your .NET code | Call S3, SQS, Parameter Store |

### Task definition

```json
{
  "family": "orders-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ordersExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/ordersTaskRole",
  "containerDefinitions": [{
    "name": "orders-api",
    "image": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/orders-api:1.4.0",
    "portMappings": [{ "containerPort": 8080 }],
    "environment": [{ "name": "ASPNETCORE_ENVIRONMENT", "value": "Production" }],
    "stopTimeout": 30,
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/orders-api",
        "awslogs-region": "ap-south-1",
        "awslogs-stream-prefix": "api"
      }
    }
  }]
}
```

Create the log group `/ecs/orders-api` first, and set its retention.

### Create the service

```bash
aws ecs create-cluster --cluster-name shop

aws ecs register-task-definition --cli-input-json file://taskdef.json

aws ecs create-service \
  --cluster shop --service-name orders-api \
  --task-definition orders-api --desired-count 2 --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-a,subnet-b],securityGroups=[sg-app],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=<tg-arn>,containerName=orders-api,containerPort=8080" \
  --health-check-grace-period-seconds 60 \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},minimumHealthyPercent=100,maximumPercent=200"
```

### Networking and security groups

```
sg-alb : 443  from internet
sg-app : 8080 from sg-alb
sg-db  : 1433 from sg-app
```

### Health check

Point the ALB target group at `/health/live`. ECS **replaces** tasks that fail ALB checks, so if the check includes the database, a database outage makes ECS keep restarting healthy tasks. Watch the database with its own alarm.

### Auto scaling

```bash
aws application-autoscaling register-scalable-target \
  --service-namespace ecs --resource-id service/shop/orders-api \
  --scalable-dimension ecs:service:DesiredCount --min-capacity 2 --max-capacity 10

aws application-autoscaling put-scaling-policy \
  --service-namespace ecs --resource-id service/shop/orders-api \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu60 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration \
  '{"TargetValue":60,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"}}'
```

### Zero-downtime release

```
New task definition revision → ECS starts new tasks → ALB health check passes
→ old tasks drain → old tasks stop
```

- **Circuit breaker** rolls back if new tasks keep failing.
- Lower the ALB **deregistration delay** (default 300 s) to about 30 s for short requests, so deploys are faster.
- For instant switch-back, use **blue-green**.

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| Cannot pull image | No NAT or VPC endpoints, or execution role lacks ECR permission |
| Task starts then stops | Read **stopped reason** and container logs: missing config, startup exception |
| Targets unhealthy | Wrong port or path, security group, slow startup (raise grace period) |
| AccessDenied from code | Permission is on the execution role but belongs on the **task role** |
| Exit code 137 | Often out of memory: check memory metrics |

---

## 3. Way 2: EKS + EC2 nodes

### Architecture

```
User → Route 53 → ALB (created by the Ingress)
                    │
                    ▼
  EKS cluster
   ├── Control plane            (managed by AWS)
   └── Managed node group       (EC2 in private subnets, 2+ AZs)
         ├── Node A: Pod orders-api
         └── Node B: Pod orders-api
                    │
                    └──→ RDS, S3, SQS
```

### Words to know

| Kubernetes | Meaning | Close ECS idea |
|---|---|---|
| Node | EC2 machine that runs pods | (hidden in Fargate) |
| Pod | One running copy | Task |
| Deployment | Keeps N pods, does rollouts | Service |
| Service | Stable internal address for pods | Service discovery |
| Ingress | HTTP routing from outside | ALB rules |
| ConfigMap / Secret | Settings and sensitive values | `environment` / `secrets` |

### Steps

1. Push the image to ECR.
2. Create the cluster and node group.
3. Install the add-ons: **AWS Load Balancer Controller**, **metrics-server**, **EKS Pod Identity Agent**.
4. Give the pods an IAM role.
5. Apply the YAML.
6. Verify, then configure scaling.

### Create the cluster

```bash
eksctl create cluster --name shop --region ap-south-1 \
  --managed --nodes 2 --nodes-min 2 --nodes-max 6 \
  --node-type t3.large --node-private-networking
```

In companies this is usually done with Terraform or CDK. **EKS Auto Mode** is an option where AWS manages much more of the node side.

### IAM for pods

Don't put permissions on the node role, or every pod on that node gets them. Use **EKS Pod Identity** (or the older **IRSA**).

```bash
aws eks create-pod-identity-association \
  --cluster-name shop --namespace shop \
  --service-account orders-api \
  --role-arn arn:aws:iam::123456789012:role/ordersPodRole
```

Your .NET code stays `new AmazonS3Client()`; use a current AWS SDK version.

### k8s/app.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata: { name: shop }
---
apiVersion: v1
kind: ServiceAccount
metadata: { name: orders-api, namespace: shop }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders-api, namespace: shop }
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  selector:
    matchLabels: { app: orders-api }
  template:
    metadata:
      labels: { app: orders-api }
    spec:
      serviceAccountName: orders-api
      terminationGracePeriodSeconds: 45
      topologySpreadConstraints:          # spread across AZs
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app: orders-api }
      containers:
        - name: api
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/orders-api:1.4.0
          ports: [{ containerPort: 8080 }]
          env:
            - { name: ASPNETCORE_ENVIRONMENT, value: Production }
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits:   { memory: 512Mi }
          lifecycle:
            preStop: { sleep: { seconds: 10 } }   # let the ALB stop sending traffic
          startupProbe:
            httpGet: { path: /health/live, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
---
apiVersion: v1
kind: Service
metadata: { name: orders-api, namespace: shop }
spec:
  selector: { app: orders-api }
  ports: [{ port: 80, targetPort: 8080 }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: orders-api
  namespace: shop
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /health/live
    alb.ingress.kubernetes.io/certificate-arn: <acm-certificate-arn>
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: orders-api
                port: { number: 80 }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: orders-api, namespace: shop }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: orders-api }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 60 }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: orders-api, namespace: shop }
spec:
  minAvailable: 1
  selector:
    matchLabels: { app: orders-api }
```

### Deploy and verify

```bash
kubectl apply -f k8s/app.yaml
kubectl -n shop rollout status deployment/orders-api
kubectl -n shop get pods,ingress
kubectl -n shop logs deploy/orders-api
kubectl -n shop rollout undo deployment/orders-api   # rollback
```

### Secrets

The code above reads **Parameter Store** directly using the pod's IAM role. Other choices: the **Secrets Store CSI driver** with the AWS provider, or **External Secrets Operator**. A plain Kubernetes Secret is only base64 encoded, so never commit it to git.

### Two levels of scaling (very common question)

| Level | Tool | Adds |
|---|---|---|
| Pods | **HPA** | More copies of the app |
| Nodes | **Karpenter** or Cluster Autoscaler | More EC2 machines when pods cannot be scheduled |

### Logs and monitoring

Install the **CloudWatch Observability add-on** (Container Insights), or use Fluent Bit with Prometheus and Grafana.

### Troubleshooting

| Status | Check |
|---|---|
| `ImagePullBackOff` | Image name or tag, node ECR permission, network |
| `CrashLoopBackOff` | `kubectl logs --previous`, missing config |
| `Pending` | `kubectl describe pod`: not enough node capacity |
| `OOMKilled` | Memory limit too low or a leak |
| Running but not Ready | Readiness probe failing, often the database |
| Ingress has no address | Load Balancer Controller logs, subnet tags |

---

## 4. CI/CD for both

```
Commit → build + test → scan → docker build → push to ECR (tag = git SHA)
       → deploy Dev → tests → approval → deploy Prod → auto rollback on failure
```

The pipeline differs only in the last step:

```bash
# ECS
aws ecs register-task-definition --cli-input-json file://taskdef.json
aws ecs update-service --cluster shop --service orders-api --task-definition orders-api
aws ecs wait services-stable --cluster shop --services orders-api

# EKS
aws eks update-kubeconfig --name shop --region ap-south-1
kubectl -n shop set image deployment/orders-api api=$REPO:$GIT_SHA
kubectl -n shop rollout status deployment/orders-api --timeout=5m
```

With Helm or GitOps (Argo CD), change the image tag in git instead of using `set image`.

After the ECS wait, check which revision is running: if the circuit breaker rolled back, the service is stable on the **old** version.

---

## 5. Best practices checklist

**Application**
- [ ] Stateless: cache and session in Redis, files in S3
- [ ] Separate live and ready health endpoints
- [ ] Graceful shutdown
- [ ] Structured JSON logs with a correlation or trace ID
- [ ] Retries and timeouts on database and HTTP calls

**Image**
- [ ] Multi-stage build, non-root user, `.dockerignore`
- [ ] Version or SHA tags, immutable, never only `latest`
- [ ] Image scanning on

**Security**
- [ ] IAM role per service (task role or Pod Identity), least privilege
- [ ] No secrets in image, git or plain environment files
- [ ] App and database in private subnets, HTTPS at the ALB

**Reliability**
- [ ] At least 2 copies in 2 AZs
- [ ] Auto scaling with a sensible maximum
- [ ] Automatic rollback
- [ ] Database changes backward compatible

**Operations**
- [ ] Alarms: 5xx, p99 latency, CPU, memory, unhealthy targets
- [ ] Log retention set
- [ ] Infrastructure as code (Terraform or CDK)
- [ ] EF Core migrations run as a **pipeline step**, not at app startup (several copies would race)

---

## 6. How to decide

```
Already using Kubernetes, or need its tools / portability?
   ├── Yes → EKS
   └── No  → ECS + Fargate
```

| Factor | ECS + Fargate | EKS + EC2 |
|---|---|---|
| Setup and learning | Easy | Hard |
| Operations work | Low | High (upgrades, nodes, add-ons) |
| Cost | No cluster fee, pay per task size | Cluster fee plus nodes; can be cheaper when nodes are well filled |
| Flexibility | AWS features only | Large Kubernetes ecosystem |
| Portability | AWS only | Manifests largely reusable elsewhere |

**Recommendation:** ECS + Fargate, unless the company already runs Kubernetes.

---

## 7. Interview Q&A

**Walk me through deploying a .NET API on ECS Fargate.**
"Multi-stage Docker build, push to ECR with the git SHA. A task definition sets image, CPU, memory, roles and logging. An ECS service runs at least two tasks in private subnets behind an ALB, with target tracking auto scaling and rolling deploys with a circuit breaker."

**And on EKS?**
"Same image in ECR. A Deployment with probes and resource requests, a Service, and an Ingress that creates an ALB. Pod Identity gives AWS access, HPA scales pods, Karpenter or Cluster Autoscaler scales nodes, and the pipeline does a rolling update with rollback."

**Why choose ECS over EKS?**
"Less to operate. If the team has no Kubernetes need, EKS adds upgrades, add-ons and learning cost without enough benefit."

**Why choose EKS over ECS?**
"The organisation already standardises on Kubernetes, needs its ecosystem such as Helm, operators or service mesh, or runs across clouds or on-premises."

**Liveness vs readiness?**
"Liveness failure restarts the container. Readiness failure only stops traffic to it. So the database belongs in readiness, not liveness."

---

## Related notes

- [ECS Fargate end to end](../08_Containers/3_Deploy-DotNet-API-On-ECS-Fargate.md)
- [Kubernetes end to end](../../Kubernetes/09_Deploy-DotNet-API-End-to-End.md)
- [AWS interview Q&A](AWS-Interview-QnA-DotNet.md)
