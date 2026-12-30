# 6. API Gateway

## Problem
A Lambda has no URL a browser can call. You need `https://api.shop.com/orders/42` with authentication, rate limits and routing before requests reach code.

## What it is
**API Gateway** = managed front door for APIs: receives HTTP, checks it, forwards to a backend (usually Lambda). Same idea as the YARP / Ocelot gateway note (`13_ApiGateway.md`), but fully managed.
```
Angular (browser) -> https://api.shop.com/orders/42
                  -> API Gateway (JWT check, throttle, route)
                  -> Lambda (C# handler)
```
Angular only knows the API Gateway URL; the Lambda stays hidden.

Trigger-based Lambdas (S3, SQS, schedule, DynamoDB stream, SNS) are called by AWS directly and **do not need** API Gateway. It is only for HTTP requests from clients.

**Lambda Function URL**: a built-in direct HTTPS address for a function, no extra service, but no throttling / JWT authorizer / routing. OK for quick internal tools; real APIs use API Gateway.

## YARP / Ocelot vs API Gateway
| | YARP / Ocelot | API Gateway |
|---|---|---|
| Servers | You host and scale | None, managed |
| Routing | Yes | Yes |
| Auth, rate limiting | You configure | Built in (JWT authorizer, throttling) |
| API keys, usage plans, caching, validation | Build/add packages | Built in (REST API) |
| Custom domain + TLS | You manage | Built in |
| Scaling | What you provision | Automatic |
| Cost | Server cost | Per request |
Managed YARP plus extras.

## Types
| | HTTP API | REST API | WebSocket API |
|---|---|---|---|
| Cost | **~70% cheaper** | Higher | Per message |
| Speed | Lower latency | Slightly slower | - |
| Features | Routes, JWT auth, CORS, Lambda/HTTP integrations | **All**: API keys, usage plans, request validation, caching, WAF, per-method throttling | Two-way real time |
| Use | **Most new APIs** | Need those extras | Chat, live updates |
Default: **HTTP API** unless you need API keys, usage plans, validation, caching or WAF.

## Features
Routing; authorization; **throttling** (rate + burst, returns 429); CORS; stages (dev/test/prod); custom domain + ACM TLS; logs/metrics; request validation and caching (REST); API keys / usage plans (REST).

## Authorization options
| Type | How | Use |
|---|---|---|
| **JWT authorizer** (HTTP API) | Gateway validates JWT (issuer, audience, signature) against Cognito/Auth0/Keycloak | Default for user-facing APIs |
| Cognito authorizer (REST) | Validates Cognito tokens | Using Cognito |
| **Lambda authorizer** | Your function returns allow/deny from token/headers; result can be cached | Custom/legacy rules |
| IAM authorization | Caller signs with AWS credentials | Service-to-service in AWS |
JWT check happens **before** Lambda runs, so unauthorized requests cost nothing.

## Integrations
| Integration | Meaning |
|---|---|
| Lambda proxy (most common) | Whole HTTP request passed to Lambda as an event; Lambda returns the response |
| HTTP | Forward to any public HTTP endpoint |
| **VPC Link** | Forward to a **private** ALB/NLB in your VPC |
| AWS service | Call SQS/DynamoDB etc. directly, no Lambda (advanced) |

```csharp
public async Task<APIGatewayHttpApiV2ProxyResponse> Handler(APIGatewayHttpApiV2ProxyRequest req, ILambdaContext ctx)
{
    var id = req.PathParameters["id"];
    var order = await _repo.GetAsync(id);
    return new APIGatewayHttpApiV2ProxyResponse {
        StatusCode = 200,
        Headers = new Dictionary<string,string> { ["Content-Type"] = "application/json" },
        Body = JsonSerializer.Serialize(order)
    };
}
```
Or run a full ASP.NET Core app via `AddAWSLambdaHosting`.

## VPC Link (API Gateway -> private containers)
Problem: .NET API runs in **private subnets**; API Gateway lives **outside your VPC**, so it can't reach private addresses. Making the ALB public would let anyone bypass API Gateway.

Solution: **VPC Link** = private tunnel from API Gateway into the VPC.
```
Browser -> API Gateway --[VPC Link]--> internal ALB --> Fargate API
           (JWT, throttling)           (private subnet, no public IP)   (private subnet)
```
- ALB is **internal** (no public IP, no internet route); only way in is the VPC Link, so all traffic passes API Gateway first. ALB SG allows traffic only from the VPC Link.
- Benefits: central auth and throttling, nothing exposed, one front door mixing Lambda and container routes (`/orders` -> Fargate, `/thumbnails` -> Lambda).
- Skip it for a simple container API: public ALB + WAF is easier and cheaper at high volume (API Gateway bills per request).

| Situation | Front door |
|---|---|
| Serverless API | API Gateway -> Lambda |
| Simple container API | Public ALB (+ WAF) -> Fargate |
| Container API + API Gateway features + full privacy | API Gateway -> VPC Link -> internal ALB -> Fargate |
| Mixed Lambda + containers | API Gateway routing to both |

## API Gateway vs ALB
| | API Gateway | ALB |
|---|---|---|
| Best for | Serverless APIs, API management | Containers / EC2 behind a LB |
| Auth / throttling / keys | Built in | Basic (OIDC auth available) |
| Cost | Per request | Per hour + capacity units |
| Very high steady volume | Costly | Cheaper |

## Limits
| Limit | Value |
|---|---|
| Integration timeout | **29 s** (REST default; HTTP API max 30 s) |
| Payload | 10 MB (Lambda sync 6 MB) |
| Default throttle | ~10,000 rps per account |
Long work: return **202 Accepted** + job id, process asynchronously (SQS -> Lambda/Fargate), client polls or gets notified.

---
# Interview Q&A

**Q1. How does a browser call a Lambda?**
Through API Gateway (HTTP API or REST API), which routes, authenticates and throttles, then invokes the Lambda (proxy integration).

**Q2. Do SQS/S3-triggered Lambdas need API Gateway?**
No. AWS invokes them directly; API Gateway is only for client HTTP requests.

**Q3. HTTP API vs REST API?**
HTTP API: cheaper, faster, core features, JWT authorizer. REST API: API keys, usage plans, request validation, caching, WAF.

**Q4. How do you secure an API Gateway endpoint?**
JWT authorizer (or Cognito / Lambda authorizer / IAM), throttling, WAF (REST), HTTPS custom domain.

**Q5. What's a VPC Link?**
A private connection from API Gateway into a VPC, to reach an internal ALB/NLB so private containers sit behind API Gateway without being public.

**Q6. API Gateway vs ALB?**
API Gateway for serverless APIs and API-management features, per-request pricing; ALB for container/EC2 backends, cheaper at high steady volume.

**Q7. A report takes 2 minutes. How do you expose it?**
29 s timeout; return 202 with job id, process asynchronously, client polls or is notified.

**Q8. Partners need keys and daily quotas?**
REST API with API keys and usage plans.

**Q9. How is API Gateway like YARP?**
Both route requests to backends and centralize cross-cutting concerns; API Gateway is managed, scales automatically and has built-in auth, throttling and keys.
