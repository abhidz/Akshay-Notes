# 06. CPU/memory and autoscaling

> **TODO (important for interviews): revisit this note**
> - [ ] Re-read requests and limits
> - [ ] Re-read HPA
> - [ ] Open the HPA file in my repo and note the questions
> - [ ] Rewrite this note in simpler words after that

**In short**
- **Request** = what the Pod is guaranteed
- **Limit** = the most it can use (too much memory and it's killed)
- **HPA** = adds more Pods when busy

## Problem
One Pod can eat all the memory of a node and hurt the others. And 3 Pods may not be enough during a sale.

## Requests and limits

| | Meaning |
|---|---|
| Request | The amount reserved for the Pod; used to pick a node |
| Limit | The maximum it may use |

```yaml
          resources:                 # under the container
            requests:
              cpu: "250m"            # 1000m = 1 CPU core
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```

| Goes over the limit | Result |
|---|---|
| CPU | Slowed down (throttled) |
| Memory | Container killed (**OOMKilled**) and restarted |

## Autoscaling (HPA: Horizontal Pod Autoscaler)
Adds or removes Pods based on load.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-api
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70     # 70% of the CPU request
```

- Needs a metrics server in the cluster.
- With an HPA, the HPA controls the Pod count, so leave `replicas` out of the Deployment YAML.
- HPA adds **Pods**. A **cluster autoscaler** (or Karpenter on AWS) adds **nodes** when Pods have no room.

## Real-world config: `replicas` and `hpa_max`
Teams often keep these numbers per environment, for example in Terraform variables:

```
"order-api" = { replicas = 2, hpa_max = 3 }
```

Think of billing counters in a shop: 2 are open normally, and a 3rd opens when the queue grows.

| Time | Load | Pods |
|---|---|---|
| 10:00 | Normal | 2 |
| 12:00 | Sale starts, CPU high | 3 |
| 12:30 | Even more traffic | 3 (cap reached, requests slow down) |
| 14:00 | Quiet again | 2 |

This assumes `replicas` is used as the HPA minimum; check the Terraform code to confirm.

## Interview Q&A
**Request vs limit?** Request is reserved and used for scheduling; limit is the maximum.

**What is OOMKilled?** The container used more memory than its limit and was killed.

**HPA vs cluster autoscaler?** HPA scales Pods; cluster autoscaler scales nodes.
