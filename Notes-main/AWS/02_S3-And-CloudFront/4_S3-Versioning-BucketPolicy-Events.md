# 4. S3 Versioning, Bucket Policy, S3 Events

## A. Versioning
**Problem:** a bug overwrites `invoices/1001.pdf` with a blank file, or someone deletes it. Without versioning the data is gone.

**Solution:** enable versioning; S3 keeps every version.
```
PUT invoices/1001.pdf    -> v1
PUT invoices/1001.pdf    -> v2   (v1 kept)
DELETE invoices/1001.pdf -> "delete marker" added; v1 and v2 still exist
```
- Normal delete only hides the object; remove the marker to restore.
- Any older version can be read/restored by version ID.
- **Cost:** every version is billed -> lifecycle rule to expire old versions (e.g. 90 days).
- Once enabled you can only **suspend**, not fully disable.
- Extra protection for critical data: **Object Lock**, **MFA delete**.

## B. Bucket policy
Resource-based policy attached to the bucket.

Deny non-HTTPS requests:
```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::ecom-invoices", "arn:aws:s3:::ecom-invoices/*"],
  "Condition": { "Bool": { "aws:SecureTransport": "false" } }
}
```
Other uses: cross-account access, allow only CloudFront (OAC), require encryption on upload.

Defaults: **Block Public Access ON**; encryption at rest on by default (SSE-S3). SSE-KMS when audit trail / key control is needed.

## C. S3 events
**Problem:** after an upload you need to resize, scan, update DB, without polling.

S3 emits events (`ObjectCreated`, `ObjectRemoved`) to **Lambda, SQS, SNS, EventBridge**.
```
Client --presigned PUT--> S3 (ecom-uploads)
                            | ObjectCreated
                            v
                      SQS queue --> Lambda / worker
                                      |- validate type, size
                                      |- scan for malware
                                      |- create thumbnail -> S3 (thumbs/)
                                      '- update DB: status = Ready
```
C# Lambda:
```csharp
public async Task Handler(S3Event evt, ILambdaContext ctx)
{
    foreach (var r in evt.Records)
    {
        var bucket = r.S3.Bucket.Name;
        var key = Uri.UnescapeDataString(r.S3.Object.Key); // keys arrive URL-encoded
        await ProcessImageAsync(bucket, key);
    }
}
```
Gotchas:
1. **At-least-once delivery** -> duplicates possible -> idempotent handler (same idea as Inbox pattern).
2. For critical work use **S3 -> SQS -> consumer** (buffering, retries, DLQ) rather than direct to Lambda.
3. **Never write output to the prefix that triggers the event** (infinite loop + huge bill). Use a different prefix/bucket or prefix/suffix filters.
4. Keys are URL-encoded (space -> `+`); decode them.

---
# Interview Q&A

**Q1. How do you protect against accidental deletion or overwrite?**
Enable versioning, add Object Lock / MFA delete for critical data, and a lifecycle rule to expire old versions so cost stays controlled.

**Q2. What happens when you delete an object in a versioned bucket?**
S3 adds a delete marker; older versions remain and can be restored.

**Q3. How do you enforce HTTPS-only access?**
Bucket policy with an explicit Deny when `aws:SecureTransport` is false.

**Q4. How do you process a file after upload?**
S3 ObjectCreated event to SQS or Lambda; consumer validates and processes, updates DB. It is idempotent (at-least-once events) and writes output to a different prefix to avoid recursive triggers.

**Q5. Why S3 -> SQS -> Lambda rather than S3 -> Lambda?**
Buffering, retry control, DLQ, and rate control for critical workloads.

**Q6. Thumbnail Lambda reads `uploads/a.jpg`, writes `uploads/a_thumb.jpg`, trigger on `uploads/`. What goes wrong?**
Infinite loop: each thumbnail triggers another run. Write to `thumbs/` or filter the trigger.

**Q7. Which policy type is a bucket policy?**
Resource-based, so it can also grant cross-account access.
