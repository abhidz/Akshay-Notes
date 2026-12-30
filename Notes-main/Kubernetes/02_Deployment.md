# 02. Deployment

## Problem
A Pod you create yourself is not recreated if you delete it or its machine fails.

## What
A **Deployment is the manager of your Pods**: you say how many and which version, and it keeps it that way.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
spec:
  replicas: 3              # number of Pods
  selector:
    matchLabels:
      app: order-api       # which Pods it manages
  template:                # how to create each Pod
    metadata:
      labels:
        app: order-api
    spec:
      containers:
        - name: order-api
          image: order-api:v1
```

| Want | Command |
|---|---|
| Create / update | `kubectl apply -f deployment.yaml` |
| See Pods | `kubectl get pods` |
| Scale to 5 | `kubectl scale deployment order-api --replicas=5` |
| Release v2 | `kubectl set image deployment/order-api order-api=order-api:v2` |
| Go back | `kubectl rollout undo deployment/order-api` |

The file usually lives in Git, and the CI/CD pipeline applies it.

## Where to keep the YAML
Common practice: **each service keeps its own files in its own repo**.

```
order-api/                 (repo)
 ├── src/
 ├── Dockerfile
 └── k8s/
      ├── deployment.yaml
      └── service.yaml
```

- Shared, cluster-wide setup (namespaces, ingress controller) goes in a separate infrastructure repo.
- Some teams keep all deployment YAML in one separate repo that a tool such as Argo CD applies (**GitOps**).
- For dev/QA/prod differences, use **Helm** or **Kustomize** instead of copying files.

## Rolling update
```
start:  v1 v1 v1
step 1: v1 v1 v1 v2    (add new, wait until ready)
step 2: v1 v1 v2       (remove old)
...
end:    v2 v2 v2
```

**Trade-off:** v1 and v2 run together for a while, so API and database changes must be backward compatible.
No downtime also depends on readiness probes.

**ReplicaSet:** the Deployment creates it behind the scenes to keep the Pod count. You rarely touch it.

## Interview Q&A
**What does a Deployment do?** Keeps the desired number of Pods running and handles rolling updates and rollbacks.

**Deployment vs Pod?** A Pod is one instance; a Deployment manages many and replaces failed ones.

**How do you roll back?** `kubectl rollout undo deployment/<name>`.
