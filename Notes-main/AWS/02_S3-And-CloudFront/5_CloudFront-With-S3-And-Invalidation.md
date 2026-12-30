# 5. CloudFront (CDN) with S3, and Invalidation

(Generic CDN theory: `System Design/Infrastructure-and-Scaling/28_CDN.md`.)

## Problem
Images live in S3 Mumbai. A user in London pulls them across the world: slow, and every request hits S3 (cost, load).

## Solution
**CloudFront** = AWS CDN, caches content at 400+ **edge locations** near users.
```
User (London) -> Edge (London) -- cache HIT --> image (fast, S3 not touched)
                      | cache MISS
                      v
                S3 origin (Mumbai) -> copy cached at edge for next users
```
| Term | Meaning |
|---|---|
| Distribution | Your CloudFront setup (`d111.cloudfront.net` or `cdn.myshop.com`) |
| Origin | Where content lives (S3, ALB, API Gateway) |
| Edge location | Cache server near the user |
| TTL | How long the edge keeps a copy |

## Keep bucket private: Origin Access Control (OAC)
```
User -> CloudFront --(signed with OAC)--> private S3 bucket
User -> S3 directly -> 403
```
Bucket policy allows only your distribution:
```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::ecom-product-images/*",
  "Condition": { "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/E123ABC" } }
}
```
OAC replaced the older OAI. Say "OAC".

## Other benefits
HTTPS at edge (free ACM cert), cheaper data transfer than direct S3, fewer S3 requests, Shield Standard + WAF, **signed URLs/cookies** for private content, can front dynamic origins (ALB / API Gateway).

## Stale content: why users still see the old banner
```
Hour 0: User A asks /banner.jpg -> edge misses -> fetches from S3 -> caches (TTL 24h)
Hour 1: you upload a new banner.jpg to S3
Hour 2: User B asks /banner.jpg -> edge HAS a copy -> serves OLD one (never asks S3)
```

### Fix 1: Invalidation
Tells CloudFront "throw away your cached copy of this path now".
```csharp
await cloudFront.CreateInvalidationAsync(new CreateInvalidationRequest {
    DistributionId = "E123ABC",
    InvalidationBatch = new InvalidationBatch {
        CallerReference = Guid.NewGuid().ToString(),
        Paths = new Paths { Quantity = 1, Items = { "/banner.jpg" } }
    }
});
```
```
Before:  Edge: old banner.jpg     S3: new banner.jpg
Invalidate "/banner.jpg"
After:   Edge: (empty)            S3: new banner.jpg   (S3 untouched)
Next request -> miss -> fetch NEW from S3 -> cache
```
- Removes only the **edge cache**, never S3.
- **Order: upload to S3 first, then invalidate.** Invalidating first lets an edge refetch the OLD file and re-cache it.
- CloudFront can't know S3 changed: you call it yourself, or automate (S3 event -> Lambda -> invalidation).
- Asynchronous: a few minutes to reach all edges.
- First 1,000 paths/month free, then paid. Wildcard `/images/*` counts as one path.
- Clears only the edge; **browser cache** (`Cache-Control: max-age`) may still hold the old file.
- Frequent invalidation is a smell -> use versioned keys.

### Fix 2: Versioned file names (new name per change)
Uploading `banner.v2.jpg` alone changes nothing; **whatever references the file must point to the new name.** Who holds the reference decides how:

| Case | How it works |
|---|---|
| Frontend build (Angular/React) | Build emits hashed names (`main.a1b2c3.js`); only `index.html` changes (short/no cache); hashed files cached 1 year. Automatic. |
| Product images referenced from DB | New key per upload (`nike-101.v2.jpg` or GUID/hash); `UPDATE Product SET ImageKey=...`; API returns new URL. No deploy. |
| Fixed-name file hardcoded in many places | Invalidation after upload, or short TTL (e.g. 5 min). |

Rule: **immutable files = long TTL + new name per change; mutable fixed-name files = short TTL or invalidation.**

## Presigned URL vs CloudFront
| Content | Use |
|---|---|
| Product images, JS, CSS (public, cacheable) | CloudFront + private S3 (OAC) |
| User invoice (private, per user) | S3 presigned URL (or CloudFront signed URL) |
| User uploads | S3 presigned PUT |

E-commerce picture:
```
Browser -> CloudFront (cdn.myshop.com, HTTPS, WAF)
             |- /images/* -> S3 (private, OAC)   [cached, 1 year]
             '- /api/*    -> ALB -> .NET API     [not cached]
```

---
# Interview Q&A

**Q1. How do you serve product images globally and securely?**
Private S3 bucket fronted by CloudFront with OAC, so S3 only accepts CloudFront. Edge caching cuts latency and S3 load; long TTL plus versioned names for updates.

**Q2. What is OAC?**
Origin Access Control: a bucket policy that lets only a specific CloudFront distribution read the private bucket.

**Q3. Users see an old image after replacing it. Why, and fixes?**
The edge cached it until TTL expiry. Fix with an invalidation (upload first, then invalidate) or, better, a new key per version that the DB/HTML points to.

**Q4. What does an invalidation do?**
Removes cached copies at edge locations so the next request fetches from the origin. S3 is unchanged.

**Q5. Why not invalidate on every change?**
Slow (minutes), costs after 1,000 paths/month, doesn't clear browser caches. Versioned names avoid it.

**Q6. Does versioned naming need code changes?**
Something must reference the new name: build tool for frontend bundles, a DB update for product images. For fixed-name files use invalidation or short TTL.

**Q7. Presigned URL vs CloudFront?**
Presigned for private per-user content and uploads; CloudFront for public cacheable content (or signed URLs/cookies for private content at the edge).

**Q8. Cache key best practice?**
Include only what changes the response (URL by default). Adding headers/cookies/query strings lowers the hit ratio.
