# API Gateway and ALB: Interview Notes

## TL;DR
- **API Gateway** = controls APIs: auth, throttling, API keys (REST API).
- **ALB** = balances HTTP traffic across containers or servers.
- **VPC Link** = lets API Gateway reach a private target in your VPC.

## API Gateway vs ALB

| | API Gateway | ALB |
|---|---|---|
| Main job | Manage APIs | Balance traffic |
| Where | AWS-managed, outside your VPC | Inside your VPC |
| Throttling | Yes | No built-in (use WAF rate rules) |
| Auth | JWT, Cognito, IAM, custom | OIDC, Cognito, JWT validation |
| Cost | Per request | Per hour + usage |

## Two kinds of ALB

| AWS term | Also called | Terraform | Reachable from internet? |
|---|---|---|---|
| Internet-facing | Public ALB | `internal = false` | Yes, if security group allows |
| Internal | Private ALB | `internal = true` | No, not directly |

The scheme can't be changed after creation.

## Common designs

```
1. No API Gateway
   Angular -> internet-facing ALB -> private containers

2. API Gateway + containers
   Angular -> API Gateway -> VPC Link -> internal ALB -> private containers

3. Serverless
   Angular -> API Gateway -> Lambda
```

## Clearing up confusion

**Is an ALB inside the VPC?**
Yes, always. Inside the VPC does not mean private.

**Can I call a .NET API without API Gateway?**
Yes, through an internet-facing ALB.

**Why not API Gateway + public ALB?**
Clients can call the ALB directly and bypass the gateway's checks, unless you lock the ALB down.

**Does an internal ALB always need API Gateway?**
No. VPC services can call it directly. Office users can use VPN or Direct Connect. CloudFront can use a VPC origin.

**When is VPC Link needed?**
Only when API Gateway must reach a private ALB, NLB or (HTTP API) Cloud Map service. Not for Lambda.

**What does `internal` control?**
Public or private addresses. Security groups control who is allowed in.

## Interview answer
> API Gateway handles API control and ALB balances traffic. For private containers, I use API Gateway, VPC Link and an internal ALB, so internet clients can't bypass the gateway.
