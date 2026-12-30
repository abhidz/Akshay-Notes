# 1. S3 Core Concepts

## Problem
E-commerce needs to store product images, invoices (PDF), user uploads, backups. A DB is the wrong place; a server disk doesn't scale or survive a crash.

## What S3 is
**S3 (Simple Storage Service)** = object storage. Any file up to 5 TB, near-unlimited capacity, pay per GB. (AWS version of the Object-Storage note.)

## Core terms
| Term | Meaning | Example |
|---|---|---|
| Bucket | Container, globally unique name, created in one region | `ecom-product-images` |
| Object | File + metadata | `shoes/nike-101.jpg` |
| Key | Full name of the object in the bucket | `shoes/nike-101.jpg` |

```
Bucket: ecom-product-images (ap-south-1)
  ├── shoes/nike-101.jpg
  └── shoes/nike-102.jpg
```
**No real folders.** The `/` is just part of the key; the console shows it as a folder. (Interview trap.)

## Key properties
- **Durability 99.999999999% (11 nines)**: data stored across multiple AZs automatically.
- **Availability** 99.99% (Standard).
- **Strong read-after-write consistency** (since 2020). After a successful PUT, next GET returns new data. Old "eventual consistency" answers are outdated.
- Flat namespace over HTTP API (PUT/GET/DELETE). **Not a file system**: can't mount like a drive or edit part of a file; replace the whole object.
- Max object 5 TB; use **multipart upload** for large files (recommended above ~100 MB).

## C# example
```csharp
var s3 = new AmazonS3Client();   // credentials from the role

await s3.PutObjectAsync(new PutObjectRequest {
    BucketName = "ecom-invoices",
    Key = $"invoices/{orderId}.pdf",
    InputStream = pdfStream,
    ContentType = "application/pdf"
});

var response = await s3.GetObjectAsync("ecom-invoices", $"invoices/{orderId}.pdf");
```

## What goes where
| Data | Store in |
|---|---|
| Orders, users, inventory | DB (RDS / DynamoDB) |
| Images, PDFs, videos, backups, logs | **S3** |
| In the DB | Only the **S3 key** (`ImageKey = "shoes/nike-101.jpg"`) |

## Security default
Buckets are **private by default**. Keep **Block Public Access ON**. Serve files via presigned URLs or CloudFront.

---
# Interview Q&A

**Q1. What is S3?**
Regional, highly durable object storage: 11 nines durability, strong consistency, flat key-based namespace, accessed over HTTP APIs.

**Q2. Are there folders in S3?**
No. Keys are flat strings; `/` is just a character, and the console renders it as folders. Prefixes are used for listing and for policies.

**Q3. Is S3 consistent?**
Yes, strong read-after-write consistency for PUTs, overwrites and deletes since December 2020.

**Q4. Can you edit part of a file in S3?**
No. Objects are immutable; you replace the whole object. It is not a file system.

**Q5. How do you upload a very large file?**
Multipart upload: split into parts, upload in parallel, retry failed parts only, then complete.

**Q6. Where do you store product images, and what goes in the DB?**
Images in S3; the DB stores only the object key (or URL). Avoids DB bloat, slow backups and high cost.

**Q7. Is an S3 bucket regional or global?**
The bucket name is globally unique, but the bucket itself lives in one region.

**Q8. How do you protect S3 data from accidental exposure?**
Keep Block Public Access on, use least-privilege IAM and bucket policies, encrypt, and share via presigned URLs or CloudFront.
