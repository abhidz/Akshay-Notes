# 01. Kubernetes basics and Pod

## Problem
Your .NET API runs in a container. It crashes at 2 AM, or traffic grows 5x. Who restarts it or starts more copies?

## Kubernetes (K8s)
A **container orchestrator**: it runs, restarts, scales and updates containers across many machines.
(K8s = "K" + 8 letters + "s")

| Tool | Job |
|---|---|
| Docker | Builds the image and runs a container |
| Kubernetes | Manages many containers |
| AWS / Azure | Provides the machines and managed Kubernetes |

- **Cluster:** a group of machines.
- **Node:** one machine in the cluster.

## Pod
A **wrapper around your container**. Kubernetes runs Pods, not containers directly.
Analogy: a tiffin box. The food is the container, the box is the Pod.

```
Node
 ├── Pod 1 → [ order-api ]
 ├── Pod 2 → [ order-api ]
 └── Pod 3 → [ product-api ]
```

- Usually 1 Pod = 1 container = 1 instance. So 3 instances = 3 Pods.
- Each Pod has its own IP.
- Pods are temporary: a dead Pod is replaced by a new one, with a new IP.
- To handle more traffic, add more Pods.

## Two containers in one Pod (sidecar)
A small helper that runs next to your API, such as a log collector.
Like two roommates: same address, shared cupboard.

```
Pod  (IP: 10.1.0.5)
 ├── order-api      → writes  /logs/app.log ─┐
 │                                           ├── shared folder
 └── log-collector  → reads   /logs/app.log ─┘
```

- Same IP: they talk over `localhost` and can't use the same port.
- Shared storage: both can use the same folder.

## Managed Kubernetes and ECS
| Cloud | Managed Kubernetes |
|---|---|
| AWS | EKS |
| Azure | AKS |
| Google Cloud | GKE |

| | ECS | EKS |
|---|---|---|
| Orchestrator | AWS's own | Kubernetes |
| Learning | Simpler | Harder |
| Portability | Mostly AWS only | Skills work on any cloud |
| One running instance | Task | Pod |
| "Keep N running" | Service | Deployment |

**Fargate:** run containers without managing servers (works with ECS and EKS).

## Interview Q&A
**What is Kubernetes?** A container orchestrator that keeps the desired number of containers running, scales them and updates them.

**What is a Pod?** The smallest deployable unit: one or more containers that share an IP and can share storage.

**When would a Pod have two containers?** When a helper (sidecar) must run beside the app, such as a log collector.

**ECS or EKS?** ECS for a simpler AWS-only setup; EKS if the team uses Kubernetes or needs portability.
