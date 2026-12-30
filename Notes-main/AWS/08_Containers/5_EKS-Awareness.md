# 5. EKS Awareness (Kubernetes on AWS)

EKS = Amazon's **managed Kubernetes**. AWS runs the control plane (the brain); you run workloads on it. Images still come from **ECR**. Only the layer that runs them changes.

## ECS terms vs Kubernetes / EKS terms
| ECS | Kubernetes / EKS | Meaning |
|---|---|---|
| Task Definition | **Deployment YAML** (pod template) | The recipe |
| Task | **Pod** | One running copy (1+ containers) |
| Service (keep N alive) | **Deployment** (`replicas: 3`) | Keeps N pods running, rolling updates |
| Service + ALB | **Service** + **Ingress** (ALB via AWS Load Balancer Controller) | Stable address and routing |
| Cluster | **Cluster** | Same idea |
| EC2 / Fargate | **Node** (an EC2 machine) or Fargate profile | Where pods run |
| Task Role | **IRSA / Pod Identity** | Pod-level AWS permissions |
| Env vars / secrets | **ConfigMap / Secret** | Config |
| Auto Scaling | **HPA** (pods) + **Karpenter / Cluster Autoscaler** (nodes) | Scaling |

## Deployment YAML (equivalent of a Task Definition)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderservice
spec:
  replicas: 3
  selector:
    matchLabels: { app: orderservice }
  template:
    metadata:
      labels: { app: orderservice }
    spec:
      containers:
      - name: api
        image: 123456789.dkr.ecr.ap-south-1.amazonaws.com/orderservice:1.0
        ports: [{ containerPort: 8080 }]
        resources:
          requests: { cpu: "500m", memory: "1Gi" }
          limits:   { memory: "1Gi" }
        readinessProbe:
          httpGet: { path: /health, port: 8080 }
```

## Why companies pick EKS
- **Portability**: standard Kubernetes runs on any cloud.
- **Ecosystem**: Helm, Istio, ArgoCD, Prometheus.
- A platform team that already knows Kubernetes.

## Cost of EKS
- ~$73/month per cluster (control plane) + nodes.
- Steeper learning curve: networking, upgrades, RBAC, YAML.
- More to operate than ECS.

## What a .NET dev should know
- **Readiness vs liveness probes**: readiness gates traffic; liveness restarts a stuck pod.
- **Requests and limits**: exceeding the memory limit means the pod is **OOMKilled**.
- **Graceful shutdown on SIGTERM**: finish in-flight requests before the pod dies.
- **Stateless pods**: they are rescheduled freely.
- **IRSA**: no access keys in config.

## Interview line
"My team runs on EKS. The concepts map directly to ECS: pod to task, Deployment to service, node to EC2/Fargate. For a small team without Kubernetes needs I'd pick ECS Fargate; for many microservices or multi-cloud, EKS."

---
# Interview Q&A

**Q1. Map ECS concepts to Kubernetes.**
Task Definition = pod template in a Deployment, Task = Pod, Service = Deployment (+ Service/Ingress), Task Role = IRSA, Auto Scaling = HPA + node autoscaling.

**Q2. Which object keeps 3 copies of the API running?**
A Deployment with `replicas: 3` (ECS equivalent: Service with desired count 3).

**Q3. Liveness vs readiness probe?**
Readiness decides whether the pod receives traffic; liveness decides whether to restart it.

**Q4. A pod keeps restarting with OOMKilled. Why?**
It exceeded its memory limit. Raise the limit or fix the memory usage.

**Q5. How does a pod get AWS permissions?**
IRSA (IAM Roles for Service Accounts) or EKS Pod Identity: a role bound to the pod's service account, no access keys.

**Q6. Why might you not choose EKS?**
Operational overhead, cluster cost, and learning curve when the team doesn't need Kubernetes features or portability.
