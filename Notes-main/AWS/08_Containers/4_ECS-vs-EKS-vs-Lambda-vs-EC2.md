# 4. ECS vs EKS vs Lambda vs EC2

| | **EC2** | **ECS (Fargate)** | **EKS** | **Lambda** |
|---|---|---|---|---|
| What it is | Raw servers | AWS's own container orchestrator | Managed **Kubernetes** | Functions on events |
| You manage | OS, patching, scaling, deploys | Task definitions, services | Kubernetes itself (manifests, upgrades, networking) | Only code |
| Learning curve | Medium | **Low** | **High** | Low |
| Portable to other clouds | No | No (AWS-only) | **Yes** (standard Kubernetes) | No |
| Max run time | Unlimited | Unlimited | Unlimited | 15 min |
| Idle cost | Pay for servers | Pay for running tasks | Pay for tasks + ~$73/month per cluster | $0 |
| Best for | Legacy apps, GPU/special hardware, full control | **Most container APIs** | Many microservices, Kubernetes-skilled team, multi-cloud | Event-driven, spiky, scheduled |

## When to pick which
- **Lambda:** short, event-driven or spiky work (thumbnails, emails, scheduled tasks).
- **ECS Fargate:** the **default** for a .NET API or microservices on AWS. Simple, no servers.
- **EKS:** only if you need **Kubernetes specifically**: team already knows it, portability, ecosystem (Helm, service mesh, operators). More operational overhead.
- **EC2:** legacy / lift-and-shift, GPU, custom OS; cheapest for large, steady, predictable load.

## E-commerce mapping
```
Order / Catalog / Payment APIs        -> ECS Fargate
Thumbnail, email, cleanup             -> Lambda
Org-wide platform already on K8s      -> EKS
Legacy Windows / .NET Framework app   -> EC2
```

## Interview line
"My default is ECS Fargate for APIs, Lambda for event-driven pieces, EKS only if the org already runs Kubernetes or needs portability, and EC2 when I need OS-level control or the cheapest steady-state compute."

---
# Interview Q&A

**Q1. ECS vs EKS?**
ECS is simpler and AWS-native. EKS is managed Kubernetes: portable and with a large ecosystem, but costlier to run and harder to learn.

**Q2. When would you not use Fargate?**
GPU or special hardware, custom OS, or very large steady load where EC2 is cheaper.

**Q3. 5 developers, 4 .NET microservices: ECS or EKS?**
ECS Fargate. No Kubernetes expertise or portability need, and it has far less operational overhead.

**Q4. When is EKS justified?**
Many microservices, a platform team that knows Kubernetes, multi-cloud or hybrid portability, or the need for tools like Helm, ArgoCD and a service mesh.

**Q5. Lambda vs container for an API?**
Lambda for low or spiky traffic with zero idle cost; containers for steady traffic, no cold starts, and existing ASP.NET apps.
