# 09. Deploy a .NET API end to end

## Flow
```
code -> Docker image -> registry (ECR / ACR) -> kubectl apply -> Pods -> Service / Ingress
```

## Files
```
order-api/
 ├── OrderApi.csproj
 ├── Program.cs              (health endpoints: note 05)
 ├── Dockerfile
 └── k8s/
      ├── configmap.yaml     (note 04)
      ├── deployment.yaml    (notes 03, 04, 05, 06)
      └── service.yaml       (note 03)
```

## Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish OrderApi.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderApi.dll"]
```

## Steps

```bash
# 1. build
docker build -t myregistry/order-api:1.0.0 .

# 2. push (after logging in to your registry)
docker push myregistry/order-api:1.0.0

# 3. create the secret without putting it in Git
kubectl create secret generic order-api-secret \
  --from-literal=ConnectionStrings__Default="<connection-string>"

# 4. apply the YAML
kubectl apply -f k8s/

# 5. verify
kubectl rollout status deployment/order-api
kubectl get pods
kubectl port-forward service/order-api 5000:80
# then open http://localhost:5000/health/ready
```

**Local practice:** you can skip the push if your local cluster can see local Docker images (depends on how it was set up). If you have no database, leave out the database health check.

## In CI/CD
Pipeline: test -> build image -> tag with build number -> push -> update the image in YAML -> apply -> check rollout -> undo if it fails.

## Interview Q&A
**How do you deploy a .NET API to Kubernetes?** Containerize it, push the image to a registry, apply a Deployment and Service with config, secrets, probes and resource limits, expose it through Ingress, and automate with CI/CD.

**Why not use the `latest` tag?** You can't tell which version is running, and rollback becomes unreliable.
