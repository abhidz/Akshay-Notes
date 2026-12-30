# 6. Day 2 Rapid-Fire Q&A (S3 + CloudFront)

## One-line summary
```
S3 = durable private object storage -> presigned URLs for private access
   -> lifecycle rules for cost -> versioning/events for safety and automation
   -> CloudFront (OAC) for fast public delivery
```

**Q1. What is S3, and are there folders?** Regional object storage, 11 nines, strong consistency. Flat keys; `/` is just part of the name.

**Q2. What goes in the DB for an image?** Only the object key.

**Q3. Upload to a private bucket without going through the API?** API authorizes, returns a short-lived presigned PUT URL with server-chosen key; client uploads directly.

**Q4. Is a presigned URL secure?** Bearer link: authorize first, short expiry, scope to one key/action, don't log.

**Q5. Plain vs presigned URL in incognito?** Plain -> 403 on a private bucket; presigned works (signature in URL).

**Q6. Reduce S3 cost for old data?** Lifecycle: Standard -> IA (30d) -> Glacier (1y) -> expire; Intelligent-Tiering for unknown patterns.

**Q7. Colder class = lower durability?** No, all 11 nines; cost/speed/fees differ.

**Q8. Protect against accidental delete/overwrite?** Versioning (+ Object Lock / MFA delete) and a lifecycle rule for old versions.

**Q9. Enforce HTTPS-only?** Bucket policy Deny when `aws:SecureTransport` is false.

**Q10. Process a file after upload?** ObjectCreated -> SQS/Lambda; idempotent consumer; write output to another prefix.

**Q11. Why CloudFront before S3?** Lower latency, fewer S3 requests/cost, HTTPS + WAF, bucket stays private via OAC.

**Q12. What is OAC?** Bucket policy allowing only your CloudFront distribution to read the private bucket.

**Q13. Old image after replace?** Edge cached until TTL; invalidate (upload first) or use a new key per version referenced from DB/HTML.

**Q14. What does invalidation do?** Clears edge caches; S3 unchanged.

**Q15. Presigned or CloudFront?** Presigned for private per-user files and uploads; CloudFront for public cacheable content.

## Designs to remember
```
Upload:   Client -> API (authorize) -> presigned PUT -> S3 -> event -> SQS -> Lambda (scan, thumbnail, update DB)
Public:   Browser -> CloudFront (cache, WAF) -> private S3 (OAC)
Private:  Browser -> API (authorize) -> presigned GET -> S3
Cost:     Lifecycle: Standard -> IA -> Glacier -> expire
```
