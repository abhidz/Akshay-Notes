# AWS Interview Q&A for a Senior .NET Full Stack Developer

- https://www.youtube.com/watch?v=ULiPYBLcCiw
- https://www.youtube.com/watch?v=qtkWHhikLh8
- https://www.youtube.com/watch?v=GkKNxyLp_V0&list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze
- https://www.youtube.com/watch?v=y1sCHWOAZgU&t=398s

You are not expected to be an AWS engineer. You are expected to **build, deploy, secure and troubleshoot a .NET app on AWS** and to explain your trade-offs.

**How to answer any question:** one-line answer → how you would do it in .NET → one trade-off or failure case.

## Contents

0. [The big picture](#0-the-big-picture)
1. [Compute and hosting (EC2)](#1-compute-and-hosting-ec2)
2. [S3](#2-s3)
3. [Lambda](#3-lambda)
4. [SQS and SNS](#4-sqs-and-sns)
5. [API Gateway](#5-api-gateway)
6. [RDS and databases](#6-rds-and-databases)
7. [IAM and security](#7-iam-and-security)
8. [Docker and deployment](#8-docker-and-deployment)
9. [Monitoring and troubleshooting](#9-monitoring-and-troubleshooting)
10. [Networking](#10-networking)
11. [Real-world scenarios](#11-real-world-scenarios)
12. [Extra questions worth knowing](#12-extra-questions-worth-knowing)
13. [Last-day revision sheet](#13-last-day-revision-sheet)

---

## 0. The big picture

Keep this one diagram in your head. Most questions are about one box or one arrow.

```
User (Angular/React)
  │
Route 53 (DNS) → CloudFront (CDN) ──→ S3 (SPA static files)
  │
  │  /api
  ▼
ALB or API Gateway            ← public subnet
  │
  ▼
.NET API (ECS Fargate / EC2 / Lambda)   ← private subnet, 2+ AZs
  │
  ├──→ RDS SQL Server (Multi-AZ)        ← private subnet
  ├──→ ElastiCache Redis (cache)
  ├──→ S3 (user files)
  └──→ SQS / SNS ──→ Worker (.NET BackgroundService or Lambda) ──→ DLQ on failure

Across everything: IAM roles · Secrets Manager · CloudWatch · ECR + CI/CD
```

| You know in .NET / Azure terms | AWS name |
|---|---|
| Virtual machine | EC2 |
| Blob Storage | S3 |
| Azure Functions | Lambda |
| Service Bus queue / topic | SQS / SNS |
| API Management | API Gateway |
| Azure SQL | RDS for SQL Server |
| Key Vault | Secrets Manager / Parameter Store |
| Managed Identity | IAM Role |
| ACR / AKS | ECR / EKS |
| Application Insights | CloudWatch + X-Ray |

---

## 1. Compute and hosting (EC2)

### Q1. How do you deploy a .NET Core API on EC2?

1. Launch an EC2 instance (Amazon Linux or Windows Server) with an **IAM role** attached.
2. Install the ASP.NET Core runtime (or publish self-contained).
3. `dotnet publish -c Release`, upload the zip to S3, pull it onto the instance.
4. Linux: run Kestrel as a **systemd** service behind Nginx or an ALB. Windows: host in **IIS** with the ASP.NET Core Module.
5. Put it behind an **ALB**, which handles HTTPS and calls `/health`.

```ini
# /etc/systemd/system/orders-api.service
[Service]
WorkingDirectory=/var/www/orders-api
ExecStart=/usr/bin/dotnet Orders.Api.dll
Restart=always
User=www-data
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://0.0.0.0:5000
```

```csharp
builder.Services.AddHealthChecks();
app.MapHealthChecks("/health");
```

**Senior point:** "I don't deploy by RDP or SSH by hand. The pipeline does it, and the server is built from an AMI or a launch template, so any instance can be replaced."

### Q2. EC2 vs Lambda: when would you choose each?

| | EC2 | Lambda |
|---|---|---|
| You manage | OS, runtime, scaling | Only code |
| Run time | Unlimited | Max 15 minutes |
| Cost | Pay while running | Pay per request and duration |
| Scaling | You configure it | Automatic |
| Good for | Steady traffic, legacy apps, Windows services, special software | Events, spiky or low traffic, short jobs |

**Example:** the main order API with constant traffic → containers or EC2. Generating a thumbnail when a file lands in S3 → Lambda.

### Q3. How do you handle application scaling on EC2?

- **Auto Scaling Group (ASG)** across at least two AZs, behind an **ALB**.
- A **launch template** defines how to create an instance.
- **Target tracking** policy, for example "keep average CPU at 60%" or "1000 requests per target".
- **Scheduled scaling** for known peaks (sale at 9 AM).

The application must be **stateless**: no in-memory session and no files on local disk.

```csharp
// Session and cache in Redis, not in the server's memory
builder.Services.AddStackExchangeRedisCache(o =>
    o.Configuration = builder.Configuration.GetConnectionString("Redis"));
```

Also share the **Data Protection keys** (for example in Parameter Store or Redis), otherwise auth cookies issued by one server fail on another.

### Q4. What happens if an EC2 instance crashes?

- The ALB health check fails, so it **stops sending traffic** to that instance.
- The ASG **terminates it and launches a new one**. Enable ELB health checks on the ASG, otherwise it only notices VM-level failures and not a hung app.
- For a single instance with no ASG, **EC2 auto recovery** can move it to healthy hardware.
- Anything only on that machine can be lost: in-memory data and instance store. EBS volumes can survive, depending on the delete-on-termination setting.

**Say:** "I design so that losing one instance is a non-event: two or more instances, stateless, data outside the server."

### Q5. How do you deploy without downtime?

- **Rolling:** replace instances in batches (ASG instance refresh or CodeDeploy).
- **Blue-green:** build a new set, test it, switch ALB traffic, keep the old set for rollback.
- **Canary:** send 5–10% of traffic to the new version first.

The parts people forget:

- **Connection draining** (ALB deregistration delay) so in-flight requests finish.
- **Graceful shutdown** in .NET.
- **Backward-compatible database changes** (expand, then contract), because old and new code run together.

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(30));
```

---

## 2. S3

S3 is object storage: a **bucket** holds **objects**, each with a **key** (like `invoices/2026/1001.pdf`).

### Q6. How do you upload files from a .NET API to S3?

Package: `AWSSDK.S3` (plus `AWSSDK.Extensions.NETCore.Setup` for DI).

```csharp
builder.Services.AddAWSService<IAmazonS3>();

app.MapPost("/files", async (IFormFile file, IAmazonS3 s3) =>
{
    var key = $"uploads/{Guid.NewGuid()}{Path.GetExtension(file.FileName)}";

    await using var stream = file.OpenReadStream();
    await s3.PutObjectAsync(new PutObjectRequest
    {
        BucketName = "my-app-files",
        Key = key,
        InputStream = stream,
        ContentType = file.ContentType
    });

    return Results.Ok(new { key });
}).DisableAntiforgery(); // only if you use token auth; keep antiforgery for cookie auth
```

**Points to say:** no access keys in code (the SDK picks up the IAM role), never trust the client's file name, validate size and type, store only the **key** in the database.

### Q7. How do you generate pre-signed URLs?

A pre-signed URL lets the browser upload or download **directly to S3** for a limited time, without AWS credentials. Your API stays out of the data path.

```csharp
var url = await s3.GetPreSignedURLAsync(new GetPreSignedUrlRequest
{
    BucketName = "my-app-files",
    Key = key,
    Verb = HttpVerb.PUT,            // HttpVerb.GET for download
    Expires = DateTime.UtcNow.AddMinutes(10),
    ContentType = "application/pdf" // client must send the same header
});
```

```
Angular → API: "I want to upload invoice.pdf"
API → checks permission → returns pre-signed URL
Angular → PUT file directly to S3 (bucket needs CORS)
Angular → API: "done" → API verifies the object and saves the row
```

**Watch out:** anyone holding the URL can use it, so keep expiry short. A URL signed with role credentials also dies when those temporary credentials expire.

### Q8. How do you secure an S3 bucket?

- Keep **Block Public Access** on (default for new buckets).
- Grant access through **IAM roles** with only the needed actions and prefix.
- **Encryption at rest** (SSE-S3 by default, SSE-KMS when you need key control and audit).
- **HTTPS only**, enforced by bucket policy.
- **Versioning** to recover from overwrite or delete.
- **Access logging / CloudTrail data events** for audit.
- Public website content goes through **CloudFront with Origin Access Control**, not a public bucket.

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-app-files", "arn:aws:s3:::my-app-files/*"],
  "Condition": { "Bool": { "aws:SecureTransport": "false" } }
}
```

### Q9. How do you handle large file uploads?

- Use **multipart upload**: recommended above about 100 MB, required above 5 GB. Parts upload in parallel and only failed parts are retried.
- Best design: **browser → S3 directly** with pre-signed URLs (one per part).
- If it must pass through the API, **stream** it. Do not load it into a `byte[]`.

```csharp
var transfer = new TransferUtility(s3);
await transfer.UploadAsync(new TransferUtilityUploadRequest
{
    BucketName = "my-app-files",
    Key = key,
    InputStream = stream,
    PartSize = 10 * 1024 * 1024   // 10 MB
});
```

Add a **lifecycle rule to abort incomplete multipart uploads**, or you keep paying for orphan parts.

### Q10. S3 vs EBS: what's the difference?

| | S3 | EBS |
|---|---|---|
| Type | Object storage | Block storage (a virtual disk) |
| Access | HTTPS API | Attached to an EC2 instance |
| Scope | Regional, stored across AZs | Lives in one AZ |
| Size | Practically unlimited | Fixed volume size you choose |
| Use for | Files, backups, static sites, logs | OS disk, database files |

**Also:** **EFS** is a shared network file system that many Linux instances can mount. For Windows file shares, use **FSx for Windows File Server**.

---

## 3. Lambda

### Q11. How do you trigger Lambda from S3?

Configure an **S3 event notification** on the bucket (for example `s3:ObjectCreated:*`, with prefix `uploads/` and suffix `.jpg`).

```csharp
// Packages: Amazon.Lambda.Core, Amazon.Lambda.S3Events
public async Task Handler(S3Event s3Event, ILambdaContext context)
{
    foreach (var record in s3Event.Records)
    {
        var bucket = record.S3.Bucket.Name;
        var key = WebUtility.UrlDecode(record.S3.Object.Key); // keys arrive encoded
        context.Logger.LogInformation($"Processing {bucket}/{key}");
        await ProcessAsync(bucket, key);
    }
}
```

**Watch out:**

- Writing the output to the **same bucket and prefix** creates an infinite loop.
- Events can arrive **more than once**, so make processing idempotent.
- For better retry control use **S3 → SQS → Lambda**, with a DLQ.

### Q12. Can Lambda host a .NET application?

Yes. Use a managed .NET runtime or a container image. A whole ASP.NET Core API can run in Lambda with one line:

```csharp
// Package: Amazon.Lambda.AspNetCoreServer.Hosting
builder.Services.AddAWSLambdaHosting(LambdaEventSource.HttpApi);
```

The same project still runs locally on Kestrel. It does not suit long-lived connections (SignalR), in-process background services, or in-memory state.

### Q13. What are Lambda cold starts?

When no warm environment exists, AWS must create one, load the runtime and run your startup code. That first request is slower. .NET feels it because of JIT and DI setup.

**Reduce it:**

- **SnapStart** (restores from a snapshot, supported for .NET 8 and later).
- **Provisioned concurrency** (keeps environments warm, costs money).
- Give more **memory** (also gives more CPU).
- Smaller package, `ReadyToRun`, or **Native AOT**.
- Create SDK clients and `HttpClient` **once, outside the handler**.

```csharp
public class Function
{
    private static readonly IAmazonS3 S3 = new AmazonS3Client(); // reused across warm calls
}
```

### Q14. How do you handle Lambda timeouts?

- Maximum is **15 minutes**; default is **3 seconds**.
- Set the timeout from measured duration plus a margin.
- Give downstream calls a **shorter** timeout than the function, so you can log a proper error.
- Check `context.RemainingTime` in batch loops.
- Behind API Gateway the caller gives up at about **29–30 seconds**. For long work return `202 Accepted`, queue it, and let the client poll.
- Work longer than 15 minutes → **Step Functions** (split into steps) or an ECS task.

```csharp
using var cts = new CancellationTokenSource(context.RemainingTime - TimeSpan.FromSeconds(5));
await service.ProcessAsync(cts.Token);
```

### Q15. Lambda vs EC2: real-world scenarios?

| Scenario | Choice | Why |
|---|---|---|
| Resize image on upload | Lambda | Event driven, short |
| Nightly report, 5 minutes | Lambda + EventBridge schedule | No idle server |
| Nightly ETL, 2 hours | ECS task (or EC2) | Over the 15-minute limit |
| High, steady API traffic | ECS/EC2 | Cheaper, predictable latency |
| Internal tool used 50 times a day | Lambda | Near-zero cost |
| Old Windows service with COM dependency | EC2 Windows | Needs OS control |

---

## 4. SQS and SNS

### Q16. SQS vs SNS: what's the difference?

| | SQS | SNS |
|---|---|---|
| Model | Queue (point to point) | Publish/subscribe |
| Delivery | Consumer **pulls** | SNS **pushes** to subscribers |
| Storage | Kept until processed (up to 14 days) | No long-term storage |
| Receivers | One consumer group processes each message | Every subscriber gets a copy |

**Fan-out**, the most common real design:

```
OrderPlaced → SNS topic ─┬→ SQS billing-queue   → Billing worker
                         ├→ SQS email-queue     → Email worker
                         └→ SQS inventory-queue → Inventory worker
```

Each service gets its own copy, its own retries and its own DLQ. **EventBridge** is the choice when you need content-based routing across many event types.

### Q17. How do you integrate SQS with a .NET application?

Producer:

```csharp
await sqs.SendMessageAsync(new SendMessageRequest
{
    QueueUrl = queueUrl,
    MessageBody = JsonSerializer.Serialize(new OrderPlaced(orderId))
});
```

Consumer as a worker service:

```csharp
public class OrderWorker(IAmazonSQS sqs, IServiceScopeFactory scopes,
    IConfiguration config, ILogger<OrderWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        var queueUrl = config["Queues:Orders"];

        while (!ct.IsCancellationRequested)
        {
            var response = await sqs.ReceiveMessageAsync(new ReceiveMessageRequest
            {
                QueueUrl = queueUrl,
                MaxNumberOfMessages = 10,
                WaitTimeSeconds = 20          // long polling
            }, ct);

            foreach (var message in response.Messages ?? [])
            {
                try
                {
                    using var scope = scopes.CreateScope();
                    var handler = scope.ServiceProvider.GetRequiredService<IOrderHandler>();
                    await handler.HandleAsync(message.Body, ct);

                    // delete ONLY after success
                    await sqs.DeleteMessageAsync(queueUrl, message.ReceiptHandle, ct);
                }
                catch (Exception ex)
                {
                    logger.LogError(ex, "Failed message {Id}", message.MessageId);
                    // not deleted, so it comes back after the visibility timeout
                }
            }
        }
    }
}
```

In real projects, libraries like **MassTransit** or the **AWS Message Processing Framework for .NET** can handle this plumbing. Check MassTransit's licence for the version you use.

### Q18. What happens if message processing fails?

- On receive, the message is **hidden** for the **visibility timeout** (default 30 seconds).
- If you delete it, it is gone.
- If you don't (error or crash), it **becomes visible again** and is retried.
- After `maxReceiveCount` attempts it moves to the **DLQ**.

Set the visibility timeout **longer than the processing time**, or a second consumer picks up the same message while the first is still working. For long jobs, extend it with `ChangeMessageVisibilityAsync`.

### Q19. What is a Dead Letter Queue?

A separate queue that collects messages which keep failing, so one bad ("poison") message does not loop forever.

You must:

- Set a **CloudWatch alarm** on DLQ message count > 0.
- Inspect, fix the bug, then **redrive** messages back to the source queue.
- Give the DLQ a **long retention** (14 days).

A DLQ nobody watches is just silent data loss.

### Q20. How do you prevent duplicate message processing?

Assume duplicates **will** happen. Make the consumer **idempotent**: record the business key with a unique constraint, **in the same transaction** as the business change.

```csharp
public class ProcessedMessage
{
    public required string MessageKey { get; set; }  // primary key
    public DateTime ProcessedAtUtc { get; set; }
}

public async Task HandleAsync(PaymentRequested msg, CancellationToken ct)
{
    db.ProcessedMessages.Add(new ProcessedMessage
    {
        MessageKey = $"payment:{msg.PaymentId}",
        ProcessedAtUtc = DateTime.UtcNow
    });
    db.Ledger.Add(new LedgerEntry(msg.PaymentId, msg.Amount));

    try
    {
        await db.SaveChangesAsync(ct);   // both rows or neither
    }
    catch (DbUpdateException ex)
        when (ex.InnerException is SqlException { Number: 2627 or 2601 })
    {
        // already processed: ignore, and let the worker delete the message
    }
}
```

"Check if exists, then insert" alone is **not** safe: two consumers can both pass the check. The database constraint is what protects you.

### Q21. Standard vs FIFO queues?

| | Standard | FIFO |
|---|---|---|
| Order | Best effort | Strict per **MessageGroupId** |
| Duplicates | Possible (at-least-once) | Deduplicated on send within 5 minutes |
| Throughput | Nearly unlimited | Lower, high-throughput mode available |
| Name | any | must end in `.fifo` |

Use FIFO when order matters, for example events of one account (`MessageGroupId = accountId`). FIFO still needs idempotent consumers, because a failed or slow consumer can see the message again.

### Q22. How do you handle retries?

- **Queue level:** visibility timeout + `maxReceiveCount` + DLQ.
- **Inside the handler:** short retries for transient errors with **Polly**, using exponential backoff and jitter.
- **Permanent errors** (invalid data) should not be retried many times: send them to the DLQ or a failed table.

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>()
    .AddStandardResilienceHandler();  // Microsoft.Extensions.Http.Resilience
```

Don't blindly retry a non-idempotent POST such as "charge card". Send an idempotency key.

---

## 5. API Gateway

### Q23. What is API Gateway?

A managed **front door** for APIs: routing, authentication, throttling, caching (REST API type), logging, custom domains.

| Type | Use |
|---|---|
| **HTTP API** | Cheaper and simpler, the default for Lambda or HTTP backends |
| **REST API** | API keys and usage plans, request validation, caching, direct WAF |
| **WebSocket API** | Real-time two-way messaging |

### Q24. API Gateway vs Application Load Balancer?

| | API Gateway | ALB |
|---|---|---|
| Purpose | Manage and publish APIs | Distribute HTTP traffic |
| Throttling / API keys | Built in | No (use WAF rate rules) |
| Targets | Lambda, HTTP, AWS services | EC2, containers, IPs, Lambda |
| Cost model | Per request | Per hour plus capacity used |
| Request time limit | About 29–30 seconds by default | Idle timeout 60 seconds, configurable |
| Best for | Serverless, public/partner APIs | Steady high-traffic apps on ECS/EC2 |

### Q25. How do you integrate API Gateway with Lambda?

Use **Lambda proxy integration**: the gateway passes the whole request to the function and returns its response.

```csharp
// Packages: Amazon.Lambda.APIGatewayEvents
public APIGatewayHttpApiV2ProxyResponse Get(
    APIGatewayHttpApiV2ProxyRequest request, ILambdaContext context)
{
    var id = request.PathParameters["id"];
    return new()
    {
        StatusCode = 200,
        Body = JsonSerializer.Serialize(new { id }),
        Headers = new Dictionary<string, string> { ["Content-Type"] = "application/json" }
    };
}
```

Or host full ASP.NET Core with `AddAWSLambdaHosting` (Q12).

### Q26. How do you implement authentication?

- **JWT authorizer** (HTTP API) with Cognito or any OIDC provider such as Entra ID, Okta or Auth0.
- **Cognito authorizer** (REST API).
- **Lambda authorizer** for custom logic.
- **IAM auth** (SigV4) for service-to-service.

Still authorise inside the app. The gateway checks *who you are*; your code checks *whether you may see order 1001*.

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = builder.Configuration["Auth:Authority"];
        o.Audience = builder.Configuration["Auth:Audience"];
    });
// Note: Cognito access tokens carry client_id instead of aud, so validate that claim instead.
```

An **API key is not authentication**. It only identifies a client for quotas.

### Q27. How do you apply throttling and rate limiting?

- API Gateway: account, stage and route limits (**rate** and **burst**). Excess gets **429**.
- REST API **usage plans** give per-client limits with API keys.
- **AWS WAF** rate-based rules block an abusive IP.
- In the app, ASP.NET Core rate limiting:

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = 429;
    o.AddPolicy("per-user", ctx => RateLimitPartition.GetFixedWindowLimiter(
        ctx.User.Identity?.Name ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon",
        _ => new FixedWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1) }));
});
app.UseRateLimiter();
app.MapGet("/orders", GetOrders).RequireRateLimiting("per-user");
```

The in-app limiter counts **per instance**. For a global limit use the gateway, WAF or a Redis-based limiter.

---

## 6. RDS and databases

### Q28. What is Amazon RDS?

A managed relational database: SQL Server, PostgreSQL, MySQL, MariaDB, Oracle, Db2, and Aurora. AWS handles provisioning, patching, backups, point-in-time restore and failover. **You still own** schema, indexes, queries and access.

### Q29. RDS vs hosting SQL Server on EC2?

| | RDS | SQL Server on EC2 |
|---|---|---|
| Patching, backups, failover | Managed | You do it |
| OS access / `sysadmin` | No | Full |
| Some features (certain CLR, linked server or agent cases) | Restricted | All available |
| Effort | Low | High |

Choose **RDS** by default. Choose **EC2** only when you need OS access, unsupported features, or a custom HA setup.

### Q30. How do you connect .NET Core to RDS?

Same as any SQL Server. Only the server name changes to the **RDS endpoint**.

```json
"ConnectionStrings": {
  "Default": "Server=mydb.abc123.ap-south-1.rds.amazonaws.com,1433;Database=Shop;User Id=app_user;Password=<from-secrets>;Encrypt=True;"
}
```

```csharp
builder.Services.AddDbContext<ShopDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("Default"),
        sql => sql.EnableRetryOnFailure(5, TimeSpan.FromSeconds(10), null)));
```

Install the **RDS CA certificate** so encryption validates properly, rather than setting `TrustServerCertificate=True` in production. Keep RDS in a private subnet and allow port 1433 only from the app's security group.

### Q31. What is Multi-AZ?

RDS keeps a **synchronous standby in another AZ**. On failure it switches to the standby automatically and the **endpoint name stays the same**. It is for **availability**. In the classic Multi-AZ instance setup you cannot read from the standby.

### Q32. Read replicas vs Multi-AZ?

| | Multi-AZ | Read replica |
|---|---|---|
| Goal | High availability | Read scaling |
| Replication | Synchronous | Asynchronous (can lag) |
| Readable | No (classic setup) | Yes |
| Failover | Automatic | Manual promotion |
| Endpoint | Same | Separate |

For **RDS SQL Server, read replicas need Enterprise Edition**. PostgreSQL and MySQL also offer a Multi-AZ cluster option with readable standbys.

```csharp
// Reports go to the replica, writes and "read my own write" go to the primary
builder.Services.AddDbContext<ReportDbContext>(o => o
    .UseSqlServer(builder.Configuration.GetConnectionString("ReadOnly"))
    .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
```

### Q33. How do you manage database connection pooling?

- ADO.NET pools connections **per process and per unique connection string** (default max 100).
- Open late, close early. Use `DbContext` per request and `using` for `SqlConnection`.
- Never `.Result` or `.Wait()` on DB calls.
- Do the math: **10 instances × 100 = 1000 possible connections**. Set `Max Pool Size` accordingly.
- Lambda creates many small pools, so use **RDS Proxy** to share connections.

```csharp
builder.Services.AddDbContextPool<ShopDbContext>(o => o.UseSqlServer(cs));
```

`AddDbContextPool` reuses **DbContext objects**. It is not the same thing as connection pooling.

The error "timeout expired ... obtaining a connection from the pool" usually means leaked connections or slow queries holding them.

### Q34. How do you handle database failover?

Failover typically takes a minute or two with Multi-AZ. Your app should:

- Use the **RDS endpoint name**, never an IP, and not cache DNS for long.
- **Retry transient errors** (`EnableRetryOnFailure`).
- Keep transactions short.
- With retries enabled, wrap manual transactions in the execution strategy:

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    db.ChangeTracker.Clear();
    await using var tx = await db.Database.BeginTransactionAsync();
    // load, change, SaveChanges
    await tx.CommitAsync();
});
```

Test it with "reboot with failover" in a non-production environment.

---

## 7. IAM and security

### Q35. IAM Role vs IAM User?

| | IAM User | IAM Role |
|---|---|---|
| Represents | A person or an application identity | A set of permissions anyone trusted can **assume** |
| Credentials | Long-lived password or access keys | **Temporary**, rotated automatically |
| Used by | Rarely needed today (humans should use SSO) | EC2, Lambda, ECS tasks, cross-account access |

### Q36. How does an EC2 application access S3 securely?

Attach an **IAM role** to the instance (through an instance profile). The SDK fetches temporary credentials automatically. No keys in code or config.

```csharp
var s3 = new AmazonS3Client(); // no credentials passed
```

The SDK's credential chain finds: your local profile on your laptop, and the role in AWS. Same code in both places. On ECS use a **task role**; on Lambda an **execution role**.

Add an **S3 VPC endpoint** so traffic does not go through the NAT Gateway.

### Q37. What is the principle of least privilege?

Grant only the permissions needed, on only the resources needed. The invoice service may read and write `invoices/*`, not `s3:*` on every bucket. Start small, add as required, review unused permissions with **IAM Access Analyzer**.

### Q38. What is an IAM policy?

A JSON document listing **Effect, Action, Resource** and optional **Condition**.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-app-files/invoices/*"
  }]
}
```

Rules: everything is **denied by default**, and an **explicit Deny always wins**. Identity-based policies attach to users and roles; resource-based policies attach to things like buckets and queues.

### Q39. How do you store database passwords and API secrets?

In **Secrets Manager** or **Parameter Store**, never in git, `appsettings.json` or the Docker image. The app reads them through its IAM role. Locally use `dotnet user-secrets`.

```csharp
// Package: Amazon.Extensions.Configuration.SystemsManager
if (!builder.Environment.IsDevelopment())
{
    builder.Configuration.AddSystemsManager(
        $"/shop/{builder.Environment.EnvironmentName}/",
        TimeSpan.FromMinutes(5));   // reload interval
}
// Parameter /shop/Production/ConnectionStrings/Default
// is read as  ConnectionStrings:Default
```

### Q40. Secrets Manager vs Parameter Store?

| | Secrets Manager | Parameter Store |
|---|---|---|
| Built-in rotation | Yes | No |
| Cost | Per secret per month | Standard parameters are free |
| Cross-region replication | Yes | No |
| Use for | DB passwords, API keys that rotate | App config, feature values, simple secrets (`SecureString`) |

With rotation, don't cache a password forever: refresh it, or retry with the new value after a login failure.

---

## 8. Docker and deployment

### Q41. How do you containerize a .NET Core application?

Use a **multi-stage** Dockerfile.

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["Orders.Api/Orders.Api.csproj", "Orders.Api/"]
RUN dotnet restore "Orders.Api/Orders.Api.csproj"
COPY . .
RUN dotnet publish "Orders.Api/Orders.Api.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "Orders.Api.dll"]
```

Say: small runtime image, restore layer cached, **non-root** user, port **8080** (default since .NET 8), add `.dockerignore`, no secrets in the image.

### Q42. How do you deploy Docker containers to AWS?

```
Build image → push to ECR → ECS service (Fargate) → ALB → users
```

```bash
aws ecr get-login-password --region ap-south-1 |
  docker login --username AWS --password-stdin <account>.dkr.ecr.ap-south-1.amazonaws.com
docker build -t orders-api:1.4.0 .
docker tag orders-api:1.4.0 <account>.dkr.ecr.ap-south-1.amazonaws.com/orders-api:1.4.0
docker push <account>.dkr.ecr.ap-south-1.amazonaws.com/orders-api:1.4.0
```

ECS terms: **Task definition** (the recipe: image, CPU, memory, env, roles) → **Task** (a running copy) → **Service** (keeps N tasks running behind the ALB) → **Cluster** (the group).

Two roles: **execution role** lets ECS pull the image and read secrets; **task role** is what *your code* uses.

### Q43. ECS vs EKS: what's the difference?

| | ECS | EKS |
|---|---|---|
| What | AWS's own orchestrator | Managed Kubernetes |
| Learning curve | Low | High |
| Portability | AWS only | Standard Kubernetes |
| Choose when | Team wants simple, AWS-native | Already using Kubernetes, need its ecosystem or multi-cloud |

**Fargate** is not a third orchestrator. It is serverless compute for ECS or EKS, so you manage no servers.

### Q44. What is ECR?

AWS's private Docker registry. Features to mention: image scanning, lifecycle policies to delete old images, IAM-based access, **immutable tags**. Tag with a version or commit SHA, not just `latest`.

### Q45. How do you manage environment-specific configurations?

**Build once, deploy many**: the same image goes to Dev, QA and Prod, and only configuration changes.

.NET configuration order (later wins):

```
appsettings.json → appsettings.{Environment}.json → environment variables → command line
```

```json
"environment": [{ "name": "ASPNETCORE_ENVIRONMENT", "value": "Production" }],
"secrets": [{
  "name": "ConnectionStrings__Default",
  "valueFrom": "arn:aws:secretsmanager:ap-south-1:<account>:secret:shop/prod/db-abc123"
}]
```

`__` maps to `:` in .NET configuration. Secrets injected this way are read at task start, so redeploy after rotation.

### Q46. How do you implement CI/CD with Jenkins or CodePipeline?

```
Commit → restore/build → unit tests → code and dependency scan → docker build
       → push to ECR → deploy to Dev → integration tests → approval → Prod
```

```groovy
pipeline {
  agent any
  environment { IMAGE = "<account>.dkr.ecr.ap-south-1.amazonaws.com/orders-api:${GIT_COMMIT}" }
  stages {
    stage('Test')   { steps { sh 'dotnet test -c Release' } }
    stage('Image')  { steps { sh 'docker build -t $IMAGE .' } }
    stage('Push')   { steps { sh 'aws ecr get-login-password | docker login -u AWS --password-stdin <account>.dkr.ecr.ap-south-1.amazonaws.com && docker push $IMAGE' } }
    stage('Deploy') { steps { sh './deploy-ecs.sh $IMAGE' } }  // new task definition + update service
  }
}
```

AWS native: **CodePipeline** (orchestrates) + **CodeBuild** (builds, using `buildspec.yml`) + **CodeDeploy** or ECS deploy action. GitHub Actions is also common.

Infrastructure should be code too: **Terraform**, CloudFormation or **CDK** (CDK can be written in C#).

### Q47. Blue-green vs rolling deployment?

| | Rolling | Blue-green |
|---|---|---|
| How | Replace a few at a time | Full new environment, switch traffic |
| Extra capacity | Small | Double for a short time |
| Rollback | Redeploy old version | Switch traffic back (fast) |
| Versions live together | Yes | Briefly or not at all |

ECS supports both. Turn on the **deployment circuit breaker** to roll back a failing rolling deployment automatically.

---

## 9. Monitoring and troubleshooting

### Q48. What is CloudWatch?

AWS monitoring: **Metrics** (numbers), **Logs** (text), **Alarms** (notify or act), **Dashboards**, **Logs Insights** (query logs). **CloudTrail** is different: it records *who did what* in the AWS account.

### Q49. How do you monitor .NET application logs?

Write **structured JSON logs to stdout**. ECS (`awslogs` driver) and Lambda send them to CloudWatch. On EC2 install the CloudWatch agent. Serilog also works.

```csharp
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole(o => o.IncludeScopes = true);

logger.LogInformation("Order {OrderId} created in {ElapsedMs} ms", id, elapsed);
```

Logs Insights query:

```
fields @timestamp, @message
| filter @message like /"LogLevel":"Error"/
| sort @timestamp desc
| limit 50
```

Never log passwords, tokens or card data. Set log **retention**, or you keep paying forever.

### Q50. How do you identify high CPU or memory usage?

- CloudWatch: EC2 gives **CPU** by default; **memory and disk need the CloudWatch agent**. ECS gives CPU and memory per service, with Container Insights for more detail.
- Then look inside the .NET process:

```bash
dotnet-counters monitor -p <pid>     # CPU, GC, thread pool queue, exceptions
dotnet-trace collect -p <pid>        # where CPU time goes
dotnet-dump collect -p <pid>         # memory and hung threads
dotnet-gcdump collect -p <pid>       # what is on the heap
```

### Q51. How do you troubleshoot API latency?

Split the request into segments and find the slow one:

```
Client → ALB/API Gateway → app code → database / external API / queue
```

1. ALB `TargetResponseTime` or API Gateway `Latency` vs `IntegrationLatency`.
2. Traces (X-Ray / OpenTelemetry) to see time per dependency.
3. Database: RDS **Performance Insights** (now part of CloudWatch Database Insights), Query Store, execution plans.
4. App: N+1 queries, sync-over-async, thread pool starvation, missing cache.

Look at **p95/p99**, not only the average.

### Q52. How do you configure CloudWatch alarms?

Choose metric → statistic → period → threshold → how many periods → action (SNS to email/Slack, or an Auto Scaling policy).

```bash
aws cloudwatch put-metric-alarm --alarm-name orders-dlq-not-empty \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --statistic Maximum --period 60 --evaluation-periods 1 \
  --threshold 0 --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:<account>:ops-alerts
```

Useful alarms: 5xx rate, p99 latency, CPU/memory, DLQ count, **age of oldest SQS message**, RDS CPU, connections and free storage.

### Q53. How do you trace requests across microservices?

**Distributed tracing** with **OpenTelemetry**, exported to X-Ray (through the AWS Distro for OpenTelemetry) or another backend. A **trace ID** travels in headers across services.

```csharp
builder.Services.AddOpenTelemetry().WithTracing(t => t
    .AddAspNetCoreInstrumentation()
    .AddHttpClientInstrumentation()
    .AddSqlClientInstrumentation()
    .AddOtlpExporter());
```

`HttpClient` passes `traceparent` automatically. For **queues**, check that your instrumentation propagates it; if not, put a correlation ID in a message attribute and log it on both sides.

---

## 10. Networking

```
VPC 10.0.0.0/16
├── AZ-a: public 10.0.1.0/24 (ALB, NAT)   private 10.0.11.0/24 (app, DB)
└── AZ-b: public 10.0.2.0/24 (ALB, NAT)   private 10.0.12.0/24 (app, DB standby)
```

### Q54. What is a VPC?

Your own isolated virtual network in an AWS region, with your IP range, subnets, route tables and firewalls.

### Q55. Public vs private subnet?

A subnet is **public** when its route table sends `0.0.0.0/0` to an **Internet Gateway**. Otherwise it is **private**. ALB and NAT go in public; app servers and databases go in private.

### Q56. What is a Security Group?

A firewall attached to a resource (instance, ALB, RDS). **Allow rules only**, and **stateful**: reply traffic is allowed automatically.

```
alb-sg : allow 443  from 0.0.0.0/0
app-sg : allow 8080 from alb-sg
db-sg  : allow 1433 from app-sg
```

Referencing a security group instead of IP addresses is the point to mention.

### Q57. Security Group vs Network ACL?

| | Security Group | Network ACL |
|---|---|---|
| Level | Resource | Subnet |
| State | Stateful | Stateless (allow both directions) |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules together | In number order, first match wins |

### Q58. What is a NAT Gateway?

It lets resources in private subnets make **outbound** internet connections while blocking connections **initiated from** the internet. It costs per hour and per GB. Use one per AZ for availability.

### Q59. How does a private EC2 instance access the internet?

```
Private EC2 → private route table (0.0.0.0/0 → NAT Gateway)
            → NAT Gateway in public subnet → Internet Gateway → internet
```

For AWS services use **VPC endpoints** (S3 and DynamoDB gateway endpoints are free; SQS, Secrets Manager and others use interface endpoints) so traffic stays private.

To log in to a private instance, use **SSM Session Manager**, with no public IP and no open port 22 or 3389.

---

## 11. Real-world scenarios

Interviewers care about your **order of thinking**. Use: *reduce impact → find the cause → fix → prevent*.

### S1. Your .NET API on EC2 is at 95% CPU. How will you troubleshoot?

1. **Protect users first:** scale out (add instances). If it began right after a release, roll back.
2. **Scope:** one instance or all? Sudden or gradual? CloudWatch request count, deployment time.
3. **Traffic or code?** More requests (real load, bot, retry storm) → scale, throttle, WAF. Same traffic → code.
4. **Which process?** `top` or Task Manager. It may be an agent or antivirus, not your app.
5. **Inside .NET:** `dotnet-counters` (GC %, thread pool queue, exceptions/sec), then `dotnet-trace`; take a dump before restarting.
6. **Usual causes:** infinite loop, heavy serialization of large result sets, excessive allocations causing GC, exception storms, regex backtracking, sync-over-async.
7. **Prevent:** alarm at 70%, auto scaling, load test, pagination.

### S2. You must process 100,000 background jobs. How would you design it?

```
API → save batch + job rows → SQS queue → workers (ECS Fargate, auto-scaled) → DB
                                   │
                                   └→ DLQ → alarm
```

- API returns `202 Accepted` with a batch ID.
- One message per job (or small chunks). Send with `SendMessageBatchAsync` (10 per call).
- Scale workers on **backlog per task** (queue depth ÷ running tasks).
- Limit concurrency so the **database is not overwhelmed**.
- Idempotent handler, retries, DLQ.
- Track status per job so the user sees progress.
- Short jobs → **Lambda** with an SQS trigger, with maximum concurrency set and partial batch failure reporting. Long jobs → ECS or **AWS Batch**.

**Capacity math to say out loud:** 100,000 jobs × 2 seconds = 200,000 seconds of work. To finish in 1 hour you need about 56 running in parallel, so 60–70 with margin. For example 7 tasks × 10 concurrent.

### S3. An SQS message is processed twice. How do you prevent duplicate business transactions?

- **Why it happens:** at-least-once delivery, processing longer than the visibility timeout, crash after DB commit but before delete.
- **Fix:** idempotency key from the business (PaymentId, not only MessageId) + **unique constraint** in the same transaction (Q20).
- Or make the update conditional: `UPDATE Orders SET Status='Paid' WHERE Id=@id AND Status='Pending'`.
- For external calls, pass the **idempotency key to the payment provider**.
- Then raise the visibility timeout. FIFO helps but does not replace idempotency.

### S4. S3 upload succeeds but the database update fails. How do you keep consistency?

There is **no transaction across S3 and SQL Server**. Use a status-based flow:

```
1. Insert row: Status = Pending, Key = uploads/{id}
2. Upload to S3
3. Update row: Status = Ready
```

- Only `Ready` files are visible to users.
- Retry step 3; it is safe to repeat.
- A cleanup job checks old `Pending` rows: object exists → mark Ready; missing → delete row.
- S3 lifecycle rule deletes orphans under a temporary prefix.
- Alternative: **compensate** by deleting the object if the DB call fails, but the process can crash before that runs, so keep the cleanup job.
- To publish an event after a DB change, use the **Outbox pattern**: save the event in the same DB transaction and let a worker send it to SQS/SNS.

### S5. App works locally but cannot connect to AWS RDS. How do you troubleshoot?

Read the **exact error** first: timeout, login failed and certificate error point to different places.

| Symptom | Check |
|---|---|
| Timeout / server not found | RDS **security group** allows 1433 from the app's SG; same VPC or peering; route tables; NACL; correct endpoint |
| Login failed | User, password, database name, which secret was loaded |
| Certificate error | RDS CA installed, `Encrypt` settings |
| Works on laptop, not in AWS | Environment variable or secret not set; task role cannot read the secret; a public-access rule allowed only your IP |

From the app host:

```powershell
Test-NetConnection mydb.xxxx.rds.amazonaws.com -Port 1433
```
```bash
nc -zv mydb.xxxx.rds.amazonaws.com 1433
```

If the port is open, it is a configuration or login problem. If not, it is networking. **Reachability Analyzer** helps find the blocking rule. Don't "fix" it by making RDS public.

### S6. Your API takes 10 seconds. Application, database or AWS infrastructure?

1. Is it every request or some endpoints? Always, or at peak? Since when?
2. Compare **ALB `TargetResponseTime`** with the client's total time. Big gap → network, DNS, client, payload size.
3. Open a **trace**: see where the 10 seconds go.

| Where time goes | Likely cause | Fix |
|---|---|---|
| Database span | Missing index, N+1, blocking, big result | Plan, index, projection, pagination |
| External API span | Slow dependency, retries | Timeout, circuit breaker, async via queue |
| Gaps inside app | Thread pool starvation, GC, lock | Remove `.Result`, profile |
| Before the app gets it | Cold start, unhealthy targets, saturation | Scale, warm instances |

```csharp
// Typical fix: one query, only the needed columns, paged
var orders = await db.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == id)
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new OrderDto(o.Id, o.Total, o.Items.Count))
    .Take(20)
    .ToListAsync(ct);
```

### S7. One Availability Zone goes down. How does your application keep working?

- ALB across 2+ AZs.
- ASG or ECS service spreads instances across AZs, with enough capacity left to carry the load.
- **RDS Multi-AZ** fails over.
- NAT Gateway per AZ.
- Redis with Multi-AZ failover.
- S3, SQS, SNS, Lambda are already multi-AZ within the region.
- App is stateless and retries transient errors.

**Region** failure is a different question: cross-region replicas and backups, Route 53 failover, decided by **RTO** (how fast to recover) and **RPO** (how much data you can lose).

### S8. How would you design a scalable .NET microservices application on AWS?

Example, e-commerce:

```
CloudFront + S3 (Angular)
        │
      ALB (path routing: /catalog, /orders, /payments)
        │
   ECS Fargate services: Catalog │ Orders │ Payment
        │                   │         │        │
                          own DB    own DB   own DB
        │
   Orders → SNS OrderPlaced → SQS → Payment / Inventory / Email workers
```

- Services split by business capability, each owns its data.
- Sync calls only when the answer is needed now; otherwise events.
- Redis for hot reads, CloudFront for static content.
- Outbox + idempotent consumers; **Saga** for multi-service transactions.
- Timeouts, retries, circuit breakers.
- Central logs, tracing, alarms; CI/CD per service; IAM role per service.

**Say the trade-off:** "For a small team I would start with a modular monolith and split only where scaling or team ownership needs it."

### S9. How do you deploy a new version without affecting existing users?

- Blue-green or canary with health checks and automatic rollback on error-rate alarms.
- Database: **expand → deploy → backfill → contract**. Add the new column first; drop the old one only in a later release.
- Keep APIs backward compatible; version breaking changes (`/v2`).
- **Feature flags** to release code turned off.
- Queue messages: new consumers must still read old messages.
- SPA: hashed file names in S3, invalidate `index.html` in CloudFront.
- Graceful shutdown and connection draining.

### S10. How do you securely manage connection strings and secrets across environments?

- Separate **AWS accounts** for Dev, QA and Prod where possible.
- Naming like `shop/prod/db` with IAM allowing each app to read **only its own** path.
- Secrets Manager with rotation for DB passwords; Parameter Store for config.
- Read through **IAM roles**; no access keys anywhere.
- Nothing secret in git, images, pipeline logs or `appsettings.json`.
- Encrypt with KMS, audit with CloudTrail.
- If a secret leaks: **rotate first**, then clean history.

---

## 12. Extra questions worth knowing

### E1. How do you host an Angular/React front end?

Static build files in a **private S3 bucket**, served by **CloudFront** (Origin Access Control). Return `index.html` for client-side routes. API goes to ALB or API Gateway.

### E2. Where do you cache?

CloudFront (static and cacheable responses), **ElastiCache Redis** (shared data), `IMemoryCache` (small per-instance data). .NET `HybridCache` combines the last two.

```csharp
var product = await cache.GetOrCreateAsync($"product:{id}",
    async ct => await repo.GetAsync(id, ct), cancellationToken: ct);
```

### E3. DynamoDB vs RDS?

RDS for relations, joins and transactions across many tables. **DynamoDB** for key-based access at large scale with predictable latency. Design DynamoDB around your queries, and choose a partition key that spreads load.

### E4. What is a Step Function?

A managed workflow that chains steps with retries, error handling and waits. Good for an order saga or long multi-step processing.

### E5. What is EventBridge?

An event bus with content-based routing rules, plus schedules (a managed cron).

### E6. ALB vs NLB?

ALB works at HTTP level (path and host routing). NLB works at TCP/UDP level: very high throughput, static IPs.

### E7. How do you control AWS cost?

Right-size, auto scale, shut down non-prod at night, Savings Plans for steady load, S3 lifecycle rules, log retention, VPC endpoints to cut NAT charges, budgets and alerts.

### E8. What is the shared responsibility model?

AWS secures the cloud (hardware, data centres, managed service layers). You secure what you put in it (data, IAM, code, configuration, and the OS on EC2).

### E9. What are the RTO/RPO disaster recovery strategies?

Backup and restore (cheapest, slowest) → pilot light → warm standby → active-active (fastest, most expensive).

### E10. Tell me about your AWS experience (when it is limited)

Be honest and specific. For example: "My main strength is .NET architecture. On AWS I have worked with / practised X and Y. The concepts such as queues, idempotency, stateless scaling and secrets I have applied for years, and this is how they map to AWS." Only claim what you have done; follow-up questions go deep.

---

## 13. Last-day revision sheet

**Numbers** (limits change, so treat them as approximate and check the docs)

| Item | Value |
|---|---|
| Lambda max timeout / default | 15 min / 3 sec |
| Lambda memory | 128 MB to 10 GB |
| SQS visibility timeout default / max | 30 sec / 12 hours |
| SQS retention default / max | 4 / 14 days |
| SQS long polling max | 20 sec |
| SQS max message size | 1 MiB (older answers say 256 KB) |
| SQS batch size | 10 messages |
| FIFO dedup window | 5 minutes |
| S3 single PUT max | 5 GB |
| API Gateway default timeout | about 29–30 sec |
| Pre-signed URL max expiry | 7 days (less with temporary credentials) |
| ADO.NET default max pool | 100 |

**Ten lines to remember**

1. Stateless app, state in Redis, RDS or S3.
2. At least two AZs for everything.
3. Roles, never access keys.
4. Secrets in Secrets Manager or Parameter Store.
5. App and database in private subnets.
6. Every queue has a DLQ and an alarm.
7. Every consumer is idempotent.
8. Slow work goes to a queue; API returns 202.
9. Build once, deploy many, with a rollback plan.
10. Measure before you fix.
