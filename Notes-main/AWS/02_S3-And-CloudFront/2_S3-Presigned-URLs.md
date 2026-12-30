# 2. S3 Presigned URLs

## Problem
Buckets are **private**. But customers must upload a profile photo / return image, and download an invoice PDF. How, without a public bucket and without proxying every byte through the API?

## Bad options
| Option | Why bad |
|---|---|
| Public bucket | Anyone reads everything -> data leak |
| Upload/download through your API | API pays CPU, bandwidth, memory; large files hurt scaling |

## Solution: presigned URL
The API uses **its own role's permissions** to generate a **temporary signed link** for **one object and one action**. The client talks **directly to S3** with it.

```
1. Client -> API: "I want to upload photo.jpg"
2. API checks user is logged in, signs a URL (local computation, no call to S3)
3. API -> Client: https://ecom-uploads.s3...amazonaws.com/users/42/photo.jpg?X-Amz-Signature=...&X-Amz-Expires=300
4. Client -> S3 directly: PUT the file using that URL
```
File never passes through the API.

## What the URL contains
Bucket + key, action (GET/PUT), expiry, signature made with the signer's credentials. Anyone with the URL can do **that one action on that one object until expiry**, nothing else.

## It is NOT a different HTTP method
Same `GET` / `PUT`. The difference is **who holds the credentials and where the signature goes**:

| | Normal SDK call (`GetObjectAsync`) | Presigned URL |
|---|---|---|
| Who calls S3 | Your API with its role | The client (browser/mobile) |
| Signature location | `Authorization` header | URL query string |
| Client needs AWS creds? | Yes (server has them) | **No** |
| Bytes through API? | Yes | **No** |

## Plain URL vs presigned (incognito test)
**Plain URL, private bucket:**
```
https://ecom-invoices.s3.ap-south-1.amazonaws.com/invoices/1001.pdf
```
Incognito -> `403 AccessDenied` (no proof of identity).

**Presigned URL:**
```
https://ecom-invoices.s3.ap-south-1.amazonaws.com/invoices/1001.pdf
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA.../ap-south-1/s3/aws4_request
  &X-Amz-Expires=600&X-Amz-Signature=9f3c1a...
```
Incognito -> **works** (permission proof is in the URL).

S3 checks: signed by someone with permission? still within expiry? signature valid for this exact key/expiry?

```
10:00 API generates URL (expires 10:10)
10:05 anyone opens it (incognito, phone, friend) -> works
10:11 anyone opens it -> AccessDenied (expired)
```
Editing `1001.pdf` to `1002.pdf` in the URL -> `SignatureDoesNotMatch`.

## C# examples
Download (GET, 10 min):
```csharp
var url = s3.GetPreSignedURL(new GetPreSignedUrlRequest {
    BucketName = "ecom-invoices",
    Key        = $"invoices/{orderId}.pdf",
    Verb       = HttpVerb.GET,
    Expires    = DateTime.UtcNow.AddMinutes(10)
});
return Ok(new { url });
```
Upload (PUT, 5 min):
```csharp
var url = s3.GetPreSignedURL(new GetPreSignedUrlRequest {
    BucketName  = "ecom-uploads",
    Key         = $"users/{userId}/{Guid.NewGuid()}.jpg",  // server picks key
    Verb        = HttpVerb.PUT,
    ContentType = "image/jpeg",
    Expires     = DateTime.UtcNow.AddMinutes(5)
});
```

## Production rules
1. **Authorize first**: check the user owns the order BEFORE signing. The URL itself has no user check (bearer link).
2. **Short expiry** (minutes).
3. **Server picks the key** (userId + GUID); never trust client paths.
4. **Restrict uploads**: fix `ContentType`; use presigned **POST** policy to limit file size.
5. **Validate after upload**: S3 event -> Lambda to scan/check type/update DB.
6. Signer's permissions apply. If the signing role lacks `s3:PutObject`, URL fails. With role (temporary) credentials, the URL also dies when those credentials expire, so keep expiry short.
7. **Don't log the full URL**; signature is effectively a password.

## Presigned URL vs CloudFront
- Private, per-user files (invoices) -> presigned URL.
- Public, cacheable files (product images) -> CloudFront.

---
# Interview Q&A

**Q1. How do you let a user upload to a private bucket without proxying through your server?**
API authenticates the user and generates a short-lived presigned PUT URL with a server-chosen key. Client uploads directly to S3, keeping large transfers off my servers. An S3 event then triggers validation.

**Q2. Is a presigned URL secure?**
It is a bearer link: anyone with it can use it until expiry. So keep expiry short, authorize before issuing, scope to one key/action, and never log it.

**Q3. Does generating a presigned URL call S3?**
No. It is computed locally by signing with the current credentials, so it is fast and free.

**Q4. Does a presigned URL work without AWS credentials on the client (e.g., incognito)?**
Yes. The signature is in the query string, so the client needs no credentials.

**Q5. Can someone change the key in the URL to read another file?**
No. The signature covers the key, action and expiry; changing it gives `SignatureDoesNotMatch`.

**Q6. How do you limit what a client can upload?**
Server-chosen key, fixed content type, a presigned POST policy with a size limit, short expiry, and post-upload validation via S3 event + Lambda.

**Q7. Presigned URL vs CloudFront for images?**
Presigned for private per-user content; CloudFront for public cacheable content (or signed URLs/cookies for private content at the edge).
