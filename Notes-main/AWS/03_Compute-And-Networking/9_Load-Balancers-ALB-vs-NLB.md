# 9. Load Balancers: ALB vs NLB

## Problem
Several copies of the API across two AZs. Users need **one address**; something must spread requests, stop sending to crashed copies, and survive an AZ failure. (Same idea as the Nginx note; AWS version = Elastic Load Balancing, fully managed.)
```
Users -> api.shop.com -> Load Balancer -+-> API copy 1 (AZ-a)
                                        +-> API copy 2 (AZ-a)
                                        '-> API copy 3 (AZ-b)
```

## ALB vs NLB
| | **ALB** (Application) | **NLB** (Network) |
|---|---|---|
| Layer | 7 (HTTP/HTTPS) | 4 (TCP/UDP) |
| Understands | URLs, paths, headers, cookies | IPs and ports |
| Routing | Path, host, header | Port |
| Speed | Fast | Extremely fast, millions rps, very low latency |
| Static IP | No (DNS name) | **Yes** (Elastic IP per AZ) |
| Use for | Web apps, REST APIs, microservices | Non-HTTP, gaming, IoT, static IP needs |
Default for a .NET API: **ALB**. (Gateway Load Balancer = firewalls, know the name.)

## ALB building blocks
```
Listener (443, HTTPS, certificate)
  |- path /api/*   -> Target group "api"
  |- path /admin/* -> Target group "admin"
  '- default       -> Target group "web"
```
| Term | Meaning |
|---|---|
| Listener | Port + protocol the LB listens on |
| Rule | If path/host matches, forward to a target group |
| Target group | Set of targets (containers, instances, Lambdas) + health check |
| Target | One copy of the app (a Fargate task private IP) |

## Health checks
ALB calls an endpoint on each target every few seconds (`GET /health` -> 200 = healthy). A target failing N times is removed from rotation and returns when it passes again.
```csharp
builder.Services.AddHealthChecks();
app.MapHealthChecks("/health");
```
Keep it **light**; don't make all copies unhealthy when the DB is merely slow.

## In the VPC
```
Internet -> IGW -> ALB (PUBLIC subnets, AZ-a + AZ-b, sg-alb: 443 from internet)
                    -> targets in PRIVATE subnets (sg-api: 8080 from sg-alb)
```
The ALB **lives in** the public subnets (at least two AZs). ALB -> API uses private IPs over the `local` route. An **internal** ALB (private subnets) serves service-to-service calls.

## Production features
- **HTTPS termination**: ALB holds the cert (free from **ACM**), decrypts, forwards HTTP to the API.
- Redirect HTTP 80 -> HTTPS 443 via listener rule.
- **Cross-zone balancing** across AZs.
- **Sticky sessions**: avoid; keep the API stateless, session data in Redis.
- **Connection draining (deregistration delay)** lets in-flight requests finish on deploys.
- Attach **WAF**; **access logs** to S3.

## .NET gotcha: client IP
Behind the ALB, `RemoteIpAddress` is the ALB's IP. Real IP is in `X-Forwarded-For`, original scheme in `X-Forwarded-Proto`:
```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto);
app.UseForwardedHeaders();   // before auth, HTTPS redirection, rate limiting
```
Without it, rate limiting/logging see the ALB IP and HTTPS redirects can loop.

## ALB vs API Gateway
ALB: simple routing/balancing to containers. API Gateway: API keys, throttling, usage plans, request validation, Lambda integration.

## Path of one request
```
Browser -> IGW -> ALB (public subnet; sg-alb allows 443)
        -> API container (private subnet; sg-api allows 8080 from sg-alb, via local route)
```

---
# Interview Q&A

**Q1. ALB vs NLB?**
ALB = layer 7, path/host routing, HTTP features, WAF. NLB = layer 4, ultra-low latency, static IPs, TCP/UDP.

**Q2. How does the ALB know a target is unhealthy?**
Periodic health check on a path (e.g. `/health`); failing targets leave rotation until they pass again.

**Q3. Where does the ALB live, and how does it reach private API tasks?**
Public subnets across two AZs; forwards to private IPs via the local route, with sg-api accepting only sg-alb.

**Q4. Where is TLS terminated?**
At the ALB using an ACM certificate; traffic to targets is plain HTTP (or re-encrypted if required).

**Q5. Why does the API see the ALB's IP, and the fix?**
Proxy hides the client; read `X-Forwarded-For` via `UseForwardedHeaders`.

**Q6. Sticky sessions?**
Cookie pins a user to a target; avoid by keeping the API stateless with Redis for session state.

**Q7. When pick NLB?**
Static IPs, non-HTTP protocols, extreme throughput/latency needs.

**Q8. How does an ALB give Multi-AZ HA?**
Has nodes in each AZ and routes only to healthy targets across AZs.
