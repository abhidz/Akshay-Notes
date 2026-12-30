# 6. Secrets Handling

How to store passwords, connection strings, API keys and signing keys so attackers cannot find them.

## Bad (very common)

```json
// appsettings.json, committed to Git
{
  "ConnectionStrings": {
    "Default": "Server=prod-sql;User=sa;Password=P@ssw0rd123"
  },
  "Jwt": { "SigningKey": "my-super-secret-key" }
}
```

Anyone with repo access, now or in history, has the production password. Deleting the line later does not help, because Git keeps old commits.

## Right way, by environment

| Where | How |
| --- | --- |
| Local development | .NET User Secrets (`dotnet user-secrets set "Jwt:SigningKey" "..."`), stored outside the repo |
| Docker or Kubernetes | Environment variables or Kubernetes Secrets |
| Production | Azure Key Vault, AWS Secrets Manager, HashiCorp Vault |

## Same code everywhere

```csharp
var conn = builder.Configuration.GetConnectionString("Default");
```

.NET reads configuration from several sources in order (appsettings, user secrets, environment variables, Key Vault if added). Code does not change, only where the value comes from.

## 3 rules

1. Never commit secrets to Git. Add secret files to `.gitignore`.
2. Rotate them regularly, and immediately if one leaks.
3. Least privilege: the app's DB login should have only the permissions it needs, not `sa`.
