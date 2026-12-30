# 7. VPC All Together: Full Design, Flows, Troubleshooting

## Complete network (2 AZs)
```
                              Internet
                                 |
                        Internet Gateway (IGW)
                                 |
  VPC 10.0.0.0/16
   AZ-a                                  AZ-b
   [PUBLIC  10.0.1.0/24]                 [PUBLIC  10.0.2.0/24]
     Load Balancer node, NAT-A             Load Balancer node, NAT-B
   [PRIVATE 10.0.11.0/24]                [PRIVATE 10.0.12.0/24]
     .NET API (Fargate)                    .NET API (Fargate)
   [PRIVATE-DATA 10.0.21.0/24]           [PRIVATE-DATA 10.0.22.0/24]
     RDS SQL Server primary                RDS SQL Server standby
```

## Route tables
| Route table | Rows | Used by |
|---|---|---|
| Public | `10.0.0.0/16 -> local`, `0.0.0.0/0 -> IGW` | Both public subnets |
| Private-app (AZ-a) | `10.0.0.0/16 -> local`, `0.0.0.0/0 -> NAT-A` | API subnet AZ-a |
| Private-app (AZ-b) | `10.0.0.0/16 -> local`, `0.0.0.0/0 -> NAT-B` | API subnet AZ-b |
| Private-data | `10.0.0.0/16 -> local` | DB subnets (no way out) |

## Flow 1: customer places an order (inbound)
```
Browser -> IGW -> Load Balancer (public IP)
        -> API in private subnet (private IP, via local)
        -> SQL Server (private IP, via local)
        <- response returns the same way
```
## Flow 2: API calls Stripe (outbound)
```
API 10.0.11.5 -> route 0.0.0.0/0 -> NAT-A -> NAT swaps in public IP 13.233.1.1
 -> IGW -> Stripe;  Stripe replies to 13.233.1.1 -> NAT -> API
```
Code: plain `HttpClient` to `https://api.stripe.com`.

## Flow 3: Stripe webhook (inbound again)
Stripe calls **you**: inbound, so it cannot come through NAT. It arrives at the public load balancer:
```
Stripe -> https://shop.com/api/stripe-webhook -> IGW -> Load Balancer -> API
```
Verify the Stripe webhook signature in code (the endpoint is public).

## Placement summary
| Resource | Subnet | Public IP | `0.0.0.0/0` route | Why |
|---|---|---|---|---|
| Load balancer | Public | Yes | IGW | Users must reach it |
| NAT Gateway | Public | Elastic IP | IGW | Needs internet to forward calls |
| .NET API | Private | No | NAT | Hidden but can call Stripe |
| RDS SQL Server | Private-data | No | none | Fully hidden; talks only to API |

## ALB, NAT Gateway and IGW: three different things
**The load balancer and the NAT gateway have no relationship.** They are listed together only because both usually sit in a public subnet. They handle **opposite directions**:
```
User -> IGW -> ALB -> .NET app               (someone calls you: inbound)
.NET app -> NAT gateway -> IGW -> internet   (you call someone: outbound)
```
- **ALB:** receives inbound requests and spreads them over your servers.
- **NAT Gateway:** lets private resources start outbound connections (Stripe, ECR, updates); the internet cannot start a connection back.
- **IGW:** separate again. You create it and **attach it to the VPC (one per VPC)**. On its own it does nothing for a subnet until a **route table points to it**.

### To make something public (4 steps)
1. Attach an **IGW** to the VPC.
2. Add `0.0.0.0/0 -> igw-xxxx` to the subnet's **route table**.
3. Give the resource a **public IP** (an internet-facing ALB gets one automatically).
4. Allow the port in its **security group** (and don't block it in the **network ACL**).

Miss any one and the resource is unreachable from the internet (timeout).

## Troubleshooting checklists
**Users can't reach the site**
1. LB in public subnets with an IGW route?
2. LB security group allows 80/443 from anywhere?
3. Target health checks passing?

**API can't call Stripe (timeout)**
1. Private route table has `0.0.0.0/0 -> NAT`?
2. NAT in a public subnet whose route table points to IGW?
3. API security group allows outbound 443?

**API can't reach the DB**
1. Same VPC (the `local` route covers it)?
2. DB security group allows DB port from the API's security group?

## Exposure check
If the DB subnet's route table is wrongly set to `0.0.0.0/0 -> IGW`, the **route** exists, but the DB is still not reachable unless it also has a **public IP** and its **security group** allows the traffic. All three requirements must hold; defense in depth: RDS "Publicly accessible = No" + SG limited to the API's SG.

## Where does the Angular app go? (not in any subnet)
**Angular is not a server. It is static files that run in the user's browser, so it does not live in a subnet or VPC at all. Its deployment is different from a .NET REST API.**

```
Angular repo -> ng build --configuration production -> dist/ (index.html, main.js, styles.css, assets/)
             -> upload to S3 -> CloudFront (CDN) -> user's browser downloads the files and runs them
```
```
User's browser (Angular runs HERE)
   |- downloads files from -> S3 + CloudFront          (no subnet)
   '- calls the API (HTTPS) -> ALB [PUBLIC] -> .NET API [PRIVATE] -> RDS [PRIVATE-DATA]
```

| | **Angular** | **.NET API** |
|---|---|---|
| Build output | Static files (`dist/`) | Docker image |
| Where it runs | **User's browser** | Server (Fargate task) |
| Hosted on | **S3 + CloudFront** | ECS Fargate, private subnet |
| Needs subnet / VPC | **No** | Yes |
| Deploy step | `aws s3 sync dist/ s3://site --delete` + CloudFront invalidation | Push to ECR, update ECS service (rolling deploy) |
| Scaling | CloudFront scales automatically | Auto Scaling of tasks |
| Cost | Very cheap | Pay for running tasks |

```bash
ng build --configuration production
aws s3 sync dist/my-app s3://ecommerce-web --delete
aws cloudfront create-invalidation --distribution-id E123 --paths "/*"
```
The invalidation makes users get the new files instead of cached old ones (the API needs none).

- Angular's JS calls the API's public URL (the ALB), so the ALB is public and CORS must allow the Angular origin (`https://shop.com`).
- Exception: Angular **SSR** (Angular Universal) has a Node server; deploy it like the API (Fargate, private subnet, behind the ALB).

## Can I call the API from Postman? (public vs private)
Postman on your laptop is just another client on the internet. It reaches an endpoint only if the full path exists: **IGW route + public IP + security group allowing the port** (for a typical setup, the public address is the ALB's DNS name).
| Setup | Postman from laptop |
|---|---|
| API behind an internet-facing ALB (public) | Works, via the ALB URL |
| API in a private subnet, no public IP | **Cannot** reach its private IP directly (timeout) |
| ALB has a security group that blocks your IP | Blocked (timeout) |
| Private API, you are on VPN / bastion / inside the VPC | Works through the private path |

Public does not mean unprotected: still use HTTPS, JWT auth, WAF and rate limiting.

---
# Interview Q&A

**Q1. Describe the VPC design for a .NET API + SQL Server.**
One VPC, two AZs. Public subnets hold the load balancer and NAT gateways (route to IGW). Private subnets hold the API, reaching the internet through a NAT per AZ. Isolated data subnets hold RDS with only the local route. Security groups chain LB -> API -> DB.

**Q2. How does the internet reach a private API?**
Through an internet-facing load balancer in public subnets that forwards to the API's private IPs over the local route.

**Q3. How do you receive Stripe webhooks if the API is private?**
Webhooks are inbound; expose a public endpoint (ALB or API Gateway) that forwards to the private API, and verify the signature.

**Q4. DB subnet route accidentally points to the IGW. Exposed?**
Not by itself: it also needs a public IP and a security group allowing the source. Still a misconfiguration to fix; keep RDS non-public and restrict its SG to the API SG.

**Q5. Why separate private-app and private-data subnets?**
Different route tables and rules: data tier gets no outbound path and tighter network controls.

**Q6. Debug: API can't reach Stripe / can't reach DB?**
Stripe: private route to NAT, NAT in public subnet with IGW route, outbound SG. DB: same VPC local route, DB SG allows port from the API SG.

**Q7. Where do you deploy an Angular app, and how is it different from the .NET API?**
Angular builds to static files that run in the browser: host on S3 + CloudFront, no subnet, deploy by `s3 sync` + CloudFront invalidation. The API is a container on ECS Fargate in a private subnet behind a public ALB, deployed via ECR and a rolling update.

**Q8. Can you call a private API from Postman on your laptop?**
Not directly. Without an IGW route, a public IP and an open security group it has no internet path. Call it through the public ALB, or use VPN / bastion to reach private IPs.

**Q9. Are the load balancer and the NAT gateway related?**
No. Both just sit in public subnets. The ALB handles inbound traffic (users call you); the NAT gateway handles outbound traffic from private resources (you call the internet). The IGW is a third, separate component attached to the VPC.

**Q10. What does it take to make a resource reachable from the internet?**
IGW attached to the VPC, a `0.0.0.0/0 -> IGW` route in its subnet's route table, a public IP, and a security group (and network ACL) that allows the port.
