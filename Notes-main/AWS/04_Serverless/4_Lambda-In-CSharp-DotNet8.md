# 4. Lambda in C# / .NET 8

## Create a project
```bash
dotnet new install Amazon.Lambda.Templates
dotnet new lambda.EmptyFunction -n OrderEmail
```

## Three parts of a function
```csharp
// 1. How to turn event JSON into C# objects
[assembly: LambdaSerializer(typeof(Amazon.Lambda.Serialization.SystemTextJson.DefaultLambdaJsonSerializer))]

namespace OrderEmail;
public class Function
{
    // 2. Runs ONCE per environment (cold start): create reusable things
    private static readonly IAmazonSimpleEmailService Ses = new AmazonSimpleEmailServiceClient();

    // 3. Runs on EVERY call: the Handler
    public async Task Handler(SQSEvent evt, ILambdaContext ctx)
    {
        foreach (var record in evt.Records)
        {
            var order = JsonSerializer.Deserialize<OrderPlaced>(record.Body)!;
            ctx.Logger.LogInformation($"Sending email for order {order.OrderId}");
            await SendEmailAsync(order);
        }
    }
}
```
Handler setting: `OrderEmail::OrderEmail.Function::Handler`. Wrong value -> `Could not find method Handler` error: check the handler setting.

## DI
No built-in DI: build the container once (static), create a scope per call.
```csharp
private static readonly ServiceProvider Services = new ServiceCollection()
    .AddSingleton<IAmazonSimpleEmailService, AmazonSimpleEmailServiceClient>()
    .AddScoped<IEmailSender, SesEmailSender>()
    .BuildServiceProvider();

public async Task Handler(SQSEvent evt, ILambdaContext ctx)
{
    using var scope = Services.CreateScope();
    var sender = scope.ServiceProvider.GetRequiredService<IEmailSender>();
}
```
Clean Architecture layers work unchanged. `Amazon.Lambda.Annotations` offers attribute-based DI.

## Option B: whole ASP.NET Core API on Lambda
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAWSLambdaHosting(LambdaEventSource.HttpApi);  // Amazon.Lambda.AspNetCoreServer.Hosting
var app = builder.Build();
app.MapGet("/orders/{id}", (int id) => Results.Ok(new { id }));
app.Run();
```
Runs on Kestrel locally, answers API Gateway on Lambda. Good for small APIs; large steady APIs belong in containers.

## Packaging and deploy
| Method | Use |
|---|---|
| Zip (`dotnet lambda package`) | Default; runtime `dotnet8` managed by AWS |
| Container image (<=10 GB) | Large deps, or same Docker pipeline as the API |
| Native AOT | Fastest cold start; needs AOT-compatible code/libs |
```bash
dotnet tool install -g Amazon.Lambda.Tools
dotnet lambda deploy-function OrderEmail
```
Real projects: CI/CD (GitHub Actions + OIDC role) with IaC (SAM or CDK), not laptop deploys.

## Settings
| Setting | Note |
|---|---|
| Runtime | `dotnet8` |
| Memory | Start 512 MB, tune (more memory = more CPU) |
| Timeout | Default 3 s; set to real need (max 15 min); keep below SQS visibility timeout to avoid duplicates |
| Env vars | Config (table names, queue URLs); secrets in Secrets Manager (Day 9) |

## Logging and testing
`ctx.Logger.LogInformation(...)` / `Console.WriteLine` go to CloudWatch Logs. Add order/correlation id to every line. Test with AWS Mock Lambda Test Tool or xUnit calling `Handler` with a hand-built `SQSEvent`.

## Production rules
1. **Idempotent** (same event may arrive twice; Inbox-style idempotency key).
2. **Reuse clients** (static `HttpClient`, AWS clients).
3. **No state** in fields between calls.
4. **Fail loudly**: throw so Lambda retries and the message can reach the DLQ.
5. For SQS batches, return **partial batch failures** (`ReportBatchItemFailures`) so one bad message doesn't retry the whole batch.

---
# Interview Q&A

**Q1. How is a .NET Lambda structured?**
A class with static initialization (runs once per environment) and a Handler method (every call); handler setting `Assembly::Namespace.Class::Method`; serializer attribute for event JSON.

**Q2. How do you do DI in Lambda?**
Build a `ServiceProvider` once in a static field, create a scope per invocation; or use Lambda Annotations.

**Q3. Where do you create an HttpClient?**
As a static field, once per environment, to reuse connections and avoid repeating work on every warm call.

**Q4. Can an existing ASP.NET Core API run on Lambda?**
Yes with `AddAWSLambdaHosting`, behind API Gateway; best for small APIs.

**Q5. Zip vs container image?**
Zip is the simple default with a managed runtime; container image for big dependencies (up to 10 GB) or a shared Docker pipeline.

**Q6. `Could not find method Handler` error?**
Check the handler setting string against assembly, namespace, class and method.

**Q7. How do you stop one bad SQS message retrying the whole batch?**
Return partial batch failures (`ReportBatchItemFailures`).

**Q8. Timeout vs SQS visibility timeout?**
Visibility timeout should exceed the function timeout, otherwise messages reappear while still processing and create duplicates.
