# 7. Serverless API Example, When to Use It (and When Not), Day 4 Q&A

## Decision first: normal .NET API or serverless?
For a **normal .NET API** (many endpoints, steady traffic, EF Core, existing code, team knows ASP.NET Core):
```
Angular -> CloudFront -> ALB -> .NET API in a container (Fargate, private subnets) -> RDS
```
No API Gateway, no Lambda needed. ALB gives load balancing, TLS, health checks; the app gives auth/rate limiting (or add WAF).

| Situation | Choice |
|---|---|
| Normal API, steady traffic, existing ASP.NET Core | **ALB + Fargate** (default) |
| Want API Gateway features in front of containers | API Gateway -> VPC Link -> internal ALB -> Fargate |
| New small API, spiky/low traffic, tiny team, minimal ops | API Gateway + Lambda |
| Background / event work (SQS, S3, schedules) | Lambda (no API Gateway) |
| Third-party partners need API keys + quotas | API Gateway (REST API) in front |

**Why people choose API Gateway + Lambda for APIs:** pay per request (near $0 idle), no servers or scaling setup, built-in JWT auth/throttling, quick to start.
**Why you usually wouldn't for your API:** cold starts, 29 s / 6 MB limits, per-request cost at steady volume, rewriting or adapting a monolith, harder local debugging, DB connection pressure (needs RDS Proxy).

**Where Lambda earns its place in your system:** next to the container API, for event-driven and background tasks (emails, thumbnails, scheduled jobs).

## Serverless "place order" flow (know it for interviews)
```
Angular -> POST https://api.shop.com/orders (Bearer JWT)
   -> API Gateway (HTTP API): JWT authorizer, throttling, route POST /orders
   -> CreateOrder Lambda: validate, write to DynamoDB (Pending), send OrderPlaced to SQS, return 201 + orderId
   -> SQS -> SendEmail Lambda (SQS trigger, no API Gateway) ; DLQ for failures
```
Both patterns in one design: HTTP client -> API Gateway -> Lambda, and event trigger -> Lambda directly.

```csharp
public class CreateOrderFunction
{
    private static readonly IAmazonDynamoDB Db  = new AmazonDynamoDBClient();
    private static readonly IAmazonSQS      Sqs = new AmazonSQSClient();
    private static readonly string Table = Environment.GetEnvironmentVariable("TABLE_NAME")!;
    private static readonly string Queue = Environment.GetEnvironmentVariable("QUEUE_URL")!;

    public async Task<APIGatewayHttpApiV2ProxyResponse> Handler(APIGatewayHttpApiV2ProxyRequest req, ILambdaContext ctx)
    {
        var userId = req.RequestContext.Authorizer.Jwt.Claims["sub"];   // from validated JWT, not the body
        var input  = JsonSerializer.Deserialize<CreateOrderRequest>(req.Body)!;
        var orderId = Guid.NewGuid().ToString();

        await Db.PutItemAsync(Table, new() {
            ["pk"] = new() { S = $"USER#{userId}" },
            ["sk"] = new() { S = $"ORDER#{orderId}" },
            ["status"] = new() { S = "Pending" } });

        await Sqs.SendMessageAsync(Queue, JsonSerializer.Serialize(new OrderPlaced(orderId, userId)));
        return new() { StatusCode = 201, Body = JsonSerializer.Serialize(new { orderId }) };
    }
}
```
Points: identity from JWT claims; static clients/config; execution role limited to `dynamodb:PutItem` and `sqs:SendMessage`; write-then-publish is the dual-write risk (fix: DynamoDB Streams -> Lambda, or Outbox idea).

SAM (recognition only):
```yaml
CreateOrderFn:
  Type: AWS::Serverless::Function
  Properties:
    Runtime: dotnet8
    Handler: Orders::Orders.CreateOrderFunction::Handler
    MemorySize: 512
    Environment: { Variables: { TABLE_NAME: !Ref OrdersTable, QUEUE_URL: !Ref OrderQueue } }
    Events:
      Api: { Type: HttpApi, Properties: { Path: /orders, Method: POST } }
```

---
# Day 4 Rapid-Fire Q&A

**Q1. What is Lambda?** Serverless functions: AWS runs my code on events, scales to zero, bills per request and millisecond.
**Q2. How connect Lambda to an event?** Trigger configuration in AWS; handler parameter type matches the event shape.
**Q3. Cold start and fixes?** First-call delay creating an environment; SnapStart, provisioned concurrency, more memory, smaller package, static client init.
**Q4. Do cold starts matter for SQS consumers?** No, nobody is waiting.
**Q5. Reserved vs provisioned concurrency?** Reserved guarantees and caps; provisioned pre-warms.
**Q6. Lambda scales to 800 and SQL Server dies?** Reserved concurrency cap, RDS Proxy, SQS buffering.
**Q7. Lambda limits?** 15 min, 10 GB memory, 6 MB sync payload, ~1,000 concurrency, ephemeral /tmp.
**Q8. Lambda vs Fargate?** Lambda for event-driven/spiky/short; Fargate for steady APIs, long jobs, existing apps.
**Q9. Would you host your normal .NET API on API Gateway + Lambda?** Usually no: containers on Fargate behind an ALB fit steady traffic and existing ASP.NET Core code. Lambda is for event-driven/background work and small spiky APIs.
**Q10. 50 MB upload fails through API Gateway?** Payload limit; use a presigned S3 URL plus an S3 event.
**Q11. How does a browser call a Lambda?** API Gateway with a JWT authorizer and Lambda proxy integration.
**Q12. HTTP API vs REST API?** HTTP: cheaper, faster, JWT. REST: keys, usage plans, validation, caching, WAF.
**Q13. What is a VPC Link?** Private tunnel from API Gateway to an internal ALB/NLB for private container backends.
**Q14. Where do Lambda secrets live?** Secrets Manager, read once and cached; env vars hold only names/config.
**Q15. When attach Lambda to a VPC?** Only for private resources, then NAT or endpoints for outbound.
**Q16. Handler failure behavior?** Async: 2 retries then DLQ; SQS: retries then queue DLQ; handlers must be idempotent.
**Q17. Report takes 2 minutes via API Gateway?** 29 s timeout; return 202 with a job id and process asynchronously.

## One idea for Day 4
API Gateway is the HTTP front door (JWT, throttling, routing); Lambda runs the code; triggers like SQS and S3 call Lambda directly. Keep functions stateless, idempotent, least-privileged; use Fargate when work is steady, long or latency-critical.
