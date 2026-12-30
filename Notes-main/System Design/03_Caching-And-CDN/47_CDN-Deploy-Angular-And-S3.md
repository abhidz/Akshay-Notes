# CDN in practice: Angular and S3

A CDN serves copies from a server near the user and fetches from the **origin** (here S3) on a miss. It needs almost no application code: mostly **pipeline commands and infrastructure config**.

```text
Code push -> pipeline builds Angular -> S3 -> CloudFront -> users
```

## 1. Angular: publish in CI/CD

```bash
ng build --configuration production

# upload the build output to S3
aws s3 sync dist/my-app/browser s3://my-ui-bucket --delete \
  --cache-control "max-age=31536000" --exclude index.html
aws s3 cp dist/my-app/browser/index.html s3://my-ui-bucket/ \
  --cache-control "no-cache"

# tell CloudFront to drop its old copy
aws cloudfront create-invalidation --distribution-id <ID> --paths "/index.html"
```

- `index.html` is not cached for long, so users pick up new releases.
- Other JS and CSS files get a new name on each build (Angular's default hashing), so they can be cached for a year.

## 2. CloudFront: set up once (console or Terraform)

| Setting | Value |
|---|---|
| Origin | The S3 bucket |
| Access | Origin Access Control, plus a bucket policy allowing only CloudFront |
| Default root object | `index.html` |
| Angular routes (`/orders/5`) | Return `index.html` for 403/404 errors |

## 3. .NET: only the download URL changes

The S3 upload code stays the same. For public files:

```json
"Cdn": { "BaseUrl": "https://dxxxx.cloudfront.net" }
```

```csharp
var url = $"{cdnOptions.BaseUrl}/{objectKey}";   // instead of the S3 URL
```

## Public vs private files

| File | How to serve it | Cached at CDN? |
|---|---|---|
| Public (logo, JS, product image) | CloudFront URL | Yes |
| Private, many users or large (paid video) | CloudFront signed URL or cookie | Yes |
| Private, one user (invoice PDF) | S3 presigned URL with short expiry | No, goes directly to S3 |

A presigned URL does not check who the user is: anyone with the link can use it until it expires. The API checks the user first, then creates the link.

## Interview Q&A
**Does a public file need a public bucket?** No. Keep S3 private and let only CloudFront read it.

**How do users get a new UI release?** Hashed file names for JS and CSS, no long cache for `index.html`, and an invalidation.

**Public vs private content?** Public goes through the CDN; private needs a signed, short-lived URL issued after an authorization check.

Related: [CDN basics](28_CDN.md)
