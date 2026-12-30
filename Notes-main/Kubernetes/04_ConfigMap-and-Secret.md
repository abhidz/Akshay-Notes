# 04. ConfigMap and Secret

## Problem
The same Docker image must run in dev, QA and prod, with different settings. You don't want to rebuild it, or put passwords inside it.

## What
Settings kept **outside the image** and handed to the Pod when it starts.

| | ConfigMap | Secret |
|---|---|---|
| Holds | Normal settings | Sensitive values |
| Example | Log level, service URLs | Connection string, API key |

## Example

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-api-config
data:
  ASPNETCORE_ENVIRONMENT: "Production"
  PaymentApi__Url: "http://payment-api"      # "__" means nesting in .NET
---
apiVersion: v1
kind: Secret
metadata:
  name: order-api-secret
type: Opaque
stringData:                                  # example only, never commit real secrets
  ConnectionStrings__Default: "Server=db;Database=Orders;User Id=app;Password=<password>"
```

In `deployment.yaml`, under the container:

```yaml
          envFrom:
            - configMapRef:
                name: order-api-config       # all keys become environment variables
            - secretRef:
                name: order-api-secret
```

In C#, nothing Kubernetes-specific:

```csharp
var conn = builder.Configuration.GetConnectionString("Default");
var url  = builder.Configuration["PaymentApi:Url"];
```

## Full ConfigMap example: k8s/configmap.yaml

A ConfigMap is a **Kubernetes object** (a named list of key-value settings). It can have its own file, or share a file using `---`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-api-config                  # the Deployment refers to this name
data:                                     # all values are text
  ASPNETCORE_ENVIRONMENT: "Production"
  Logging__LogLevel__Default: "Warning"   # Logging:LogLevel:Default in appsettings
  PaymentApi__Url: "http://payment-api"   # another Service in the cluster
  PaymentApi__TimeoutSeconds: "30"        # quote numbers
  Features__EnableCoupons: "true"         # quote true/false
```

The same settings in `appsettings.json` would be:

```json
{
  "Logging": { "LogLevel": { "Default": "Warning" } },
  "PaymentApi": { "Url": "http://payment-api", "TimeoutSeconds": 30 },
  "Features": { "EnableCoupons": true }
}
```

Environment variables override `appsettings.json` in the default ASP.NET Core setup.

```bash
kubectl apply -f k8s/configmap.yaml
kubectl describe configmap order-api-config   # see the values
```

## Watch out
- A Secret is only **base64 encoded, not encrypted**. Anyone who can read it can decode it. Restrict access.
- In production, teams often keep the real value in AWS Secrets Manager or Azure Key Vault and sync it into the cluster.
- Environment variables are read when the Pod starts. After a change, run `kubectl rollout restart deployment/order-api`.

## Interview Q&A
**ConfigMap vs Secret?** ConfigMap for normal settings, Secret for sensitive values.

**Is a Secret encrypted?** Not by the encoding; base64 is reversible. Encryption at rest and access control are separate settings.

**How does a .NET app read them?** As environment variables (or mounted files) through `IConfiguration`.
