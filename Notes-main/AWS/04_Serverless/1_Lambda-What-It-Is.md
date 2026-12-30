# 1. What Lambda Is

## Problem
When an invoice lands in S3 you want a thumbnail or an email. With Fargate/EC2 you'd run a server idle 99% of the time and pay all day.

## Idea
**AWS Lambda**: upload **just a function**. AWS runs it **only when something triggers it**; you pay **only while it runs**. This is **serverless** (servers exist but you never create, patch or scale them; AWS owns everything below your code).
```
Event (file uploaded) -> Lambda runs your function -> done -> nothing running, nothing to pay
```
- You write a **handler** (one method that receives the event).
- AWS **scales automatically**: 1 event = 1 run, 1,000 simultaneous = ~1,000 parallel runs. No Auto Scaling setup.
- No events = **zero copies = $0** (scale to zero).

## "It's just normal C#, so what is Lambda?"
"Lambda" is only the **name of the AWS service** that runs your normal C# code.
```
Your C# code -> built into a package (zip/container) -> uploaded to Lambda -> AWS runs it when triggered
```
Like IIS running an ASP.NET app.

## How AWS knows which method to call
Function settings:
```
Runtime: dotnet8
Handler: MyApp::MyApp.Function::Handler     (assembly::namespace.class::method)
```

## Binding to an event: AWS configuration, not C# code
```
Function: ProcessInvoice
Trigger:  S3 bucket "ecom-invoices", ObjectCreated, prefix "invoices/"
```
| Trigger | Configured where | Meaning |
|---|---|---|
| S3 | Bucket event notification -> Lambda | New object -> call function |
| SQS | Lambda event source mapping -> queue | Lambda polls queue, passes messages |
| API Gateway | Route -> Lambda integration | `GET /orders` calls function |
| EventBridge | Rule with schedule -> Lambda target | Every night 2 AM |
| DynamoDB Streams | Stream -> Lambda | Item changed |
| SNS | Subscription -> Lambda | Notification arrives |

### Parameter type must match the trigger's event shape
| Trigger | Parameter type | NuGet |
|---|---|---|
| S3 | `S3Event` | `Amazon.Lambda.S3Events` |
| SQS | `SQSEvent` | `Amazon.Lambda.SQSEvents` |
| API Gateway HTTP API | `APIGatewayHttpApiV2ProxyRequest` | `Amazon.Lambda.APIGatewayEvents` |
| Custom | Your own class (JSON) | - |
A mismatch is a **runtime error** (deserialization failure / null fields), not a config error: AWS doesn't know your C# types. See CloudWatch logs; test with sample events.

## Pricing
1. **Requests** (~$0.20 per million) 2. **Duration x memory** (per ms). Free tier: 1M requests + 400,000 GB-seconds/month.
| | Fargate API | Lambda |
|---|---|---|
| Idle at 3 AM | Running, you pay | $0 |
| Busy hour | Scales per rules | Scales automatically |

## Smallest examples
```csharp
public class Function { public string Handler(string input, ILambdaContext ctx) => input.ToUpper(); }

public async Task Handler(S3Event evt, ILambdaContext ctx)
{
    foreach (var r in evt.Records) await CreateThumbnailAsync(r.S3.Bucket.Name, r.S3.Object.Key);
}
```

## Good fits
Event-driven work, scheduled jobs (instead of cron on a server), spiky traffic, glue code between services.

## In the e-commerce app
```
Order placed -> SQS -> Lambda: confirmation email
Invoice uploaded to S3 -> Lambda: virus scan + thumbnail
Nightly 2 AM (EventBridge) -> Lambda: cleanup
```
Core REST API can still run in a container; Lambda covers background and event-driven pieces.

---
# Interview Q&A

**Q1. What is Lambda?**
A serverless compute service: I upload a function, AWS runs it on events, scales it automatically (to zero when idle) and bills per request and per millisecond.

**Q2. How do you connect a function to an event?**
Configure a trigger in AWS (bucket notification, SQS event source mapping, API Gateway integration, EventBridge rule). The handler's parameter type must match the event shape.

**Q3. Who patches the OS under Lambda?**
AWS (shared responsibility: I own code, IAM role and data).

**Q4. What if the handler's parameter type doesn't match the trigger?**
Runtime deserialization error or null fields; check CloudWatch logs.

**Q5. Why is Lambda cheaper for a 5-minute nightly job?**
Billed only for those 5 minutes; no idle server.

**Q6. What is the handler setting?**
`Assembly::Namespace.Class::Method`, telling Lambda which method to invoke.
