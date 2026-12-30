# 03. Service and Ingress

## Problem
Each Pod has its own IP, and a replaced Pod gets a new one. Which address should the caller use?

## Service
One **fixed name** in front of your Pods, like a helpline number: any free agent answers.

```
OrderWeb --> http://order-api --> [Service] --> Pod 1 / Pod 2 / Pod 3
```

```csharp
client.BaseAddress = new Uri("http://order-api");
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-api
spec:
  selector:
    app: order-api     # send traffic to Pods with this label
  ports:
    - port: 80         # callers use this
      targetPort: 8080 # your app listens here
```

| Type | Reachable from | Use |
|---|---|---|
| ClusterIP (default) | Inside the cluster | API-to-API calls |
| NodePort | Outside, via a port on each node | Testing |
| LoadBalancer | Internet, via a cloud load balancer | Public app |

## Deployment vs Service: full example

| | deployment.yaml | service.yaml |
|---|---|---|
| Answers | What runs, and how many? | How do others reach it? |
| Contains | Image, replicas | Name, ports, type |

### k8s/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment               # manages the Pods
metadata:
  name: order-api              # name of this Deployment
spec:
  replicas: 3                  # run 3 instances (3 Pods)
  selector:
    matchLabels:
      app: order-api           # manage Pods having this label
  template:                    # blueprint for each Pod
    metadata:
      labels:
        app: order-api         # label put on every Pod
    spec:
      containers:
        - name: order-api
          image: myregistry/order-api:1.0.0   # Docker image to run (placeholder registry)
          ports:
            - containerPort: 8080             # port the .NET app listens on (default since .NET 8)
          env:
            - name: ASPNETCORE_ENVIRONMENT    # picks appsettings.Production.json
              value: Production
```

### k8s/service.yaml

```yaml
apiVersion: v1
kind: Service                  # fixed address for the Pods
metadata:
  name: order-api              # others call http://order-api
spec:
  type: ClusterIP              # reachable only inside the cluster
  selector:
    app: order-api             # send traffic to Pods with this label
  ports:
    - port: 80                 # port callers use
      targetPort: 8080         # forwarded to this port in the Pod
```

### Apply both

```bash
kubectl apply -f k8s/          # creates or updates everything in the folder
kubectl get pods               # expect 3 Pods
kubectl get service order-api  # see the Service
```

**Common mistake:** the label in the Pod template and the Service `selector` don't match, so the Service has no Pods to send traffic to.

## Ingress
One public entry point that routes HTTP by URL, so you don't need a load balancer per API.
It needs an **ingress controller** (such as NGINX) installed in the cluster.

```
shop.com/orders    --> order-api Service
shop.com/products  --> product-api Service
```

## Interview Q&A
**Why do we need a Service?** Pod IPs change; a Service gives a stable name and balances traffic.

**Service vs Ingress?** A Service exposes a set of Pods; Ingress routes outside HTTP traffic to Services.

**`payment-api` is called only by `order-api`. Which type?** ClusterIP.
