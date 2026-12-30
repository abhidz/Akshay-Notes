# Web hosting and networking notes

## Index
1. [IP, port, private vs public](#1-ip-port-private-vs-public)
2. [DNS and domains (Route 53)](#2-dns-and-domains-route-53)
3. [HTTPS certificates (ACM)](#3-https-certificates-acm)
4. VPC, subnets, route tables, security groups *(learnt)*
5. Load balancer *(learnt)*
6. Hosting: S3 + CloudFront (Angular), ECS Fargate (.NET) *(learnt)*

[How a request reaches my app](#how-a-request-reaches-my-app-)

---

## 1. IP, port, private vs public
- **IP** = which machine (building). **Port** = which app (flat).
- Same IP + same port = clash ❌
- Common ports: HTTP `80`, HTTPS `443`, SQL Server `1433`
- **Private** (inside my network): `10.x`, `172.16–31.x`, `192.168.x`
- **Public** (reachable on the internet): most other addresses

## 2. DNS and domains (Route 53)
- DNS = phone book 📖: turns a name into an IP
- `myapp.com` is bought. `api.myapp.com` is a free subdomain.
- **Name servers** decide who answers for my domain
- **Route 53** = AWS DNS (global). Azure has **Azure DNS**.

| Record | Meaning |
|---|---|
| **A** | Name → IPv4 address |
| **CNAME** | Name → another name (not on the root domain) |
| **Alias** | Route 53: name → AWS resource (root allowed) |

- **TTL** = how long an answer is cached

## 3. HTTPS certificates (ACM)
- HTTPS = HTTP + encryption 🔒, on port `443`
- A certificate proves the server is valid for that domain name
- **ACM** gives free public certificates for use with AWS services such as load balancers and CloudFront
- Validate domain ownership with a DNS record; ACM can then auto-renew
- For a load balancer, create the certificate in **its region**
- For CloudFront, create it in **us-east-1**

---

## How a request reaches my app 🚀

```
Type https://www.myapp.com
  → DNS asks: who handles myapp.com?  → Route 53
  → Route 53 returns load balancer IPs
  → Browser connects on 443
  → Internet gateway (enter VPC)
  → Load balancer (certificate, HTTPS)
  → .NET app (10.0.1.10:8080, private subnet)
  → Database (private subnet)
```

- **VPC** = gated society 🏘️, **security group** = watchman
- **Load balancer** = reception desk 🛎️, inside the VPC. Apps sit **behind** it.
- Route 53 only **gives the address**; the request doesn't pass through it
- With CloudFront, Angular files come from S3, and `api.myapp.com` follows the flow above
````
