# Object Storage (S3 / Azure Blob), Pre-signed URLs, CORS

Concept note (theory + interview prep). Follows [15_Multi-Tenancy.md](15_Multi-Tenancy.md).
Use case: Case Management attachments (concept only, not implemented in this repo).
Search is a separate topic: [17_Search.md](17_Search.md).

---

## 1. Why files don't belong in the DB

```csharp
public class Attachment
{
    public int Id { get; set; }
    public byte[] Content { get; set; }   // 20 MB per row  ← bad
}
```

- DB gets huge and slow (backups, restores, replication carry the files).
- DB storage is far more expensive than file storage.
- Every download goes through the API and DB (ties up connections and memory).
- Big blobs hurt caches and indexes, and slow normal queries on the same table.

## 2. Object storage

Store files in S3 / Azure Blob; keep only a **pointer** in the DB.

```
Files → S3 / Azure Blob        DB → Attachments: Id | CaseId | FileName | BlobKey | Size
```

```csharp
var blob = containerClient.GetBlobClient($"cases/{caseId}/{fileName}");
await blob.UploadAsync(fileStream);

db.Attachments.Add(new Attachment { CaseId = caseId, FileName = fileName, BlobKey = blob.Name });
await db.SaveChangesAsync();
```

- A **bucket** (S3) / **container** (Azure) holds **objects** (file + key + metadata).
- Only **put / get / delete a whole object by key**. No queries like "files where status = Open".
- Cheap, practically unlimited, very durable (multiple copies; S3 advertises 11 nines).
- Not a file system: `cases/42/report.pdf` is just a key name with slashes.
- S3 / Blob are **not NoSQL databases**; they are file storage.

Trade-offs:
- Cheap, scalable, durable; DB stays small and fast.
- **Two places to keep in sync.** Upload first, then save the row; clean up orphans later.
- No SQL-style querying of file contents.

## 3. Pre-signed URLs

Problem: `User → 200 MB → API → Storage` makes the API a pipe (memory, bandwidth, threads).

Solution: the API hands the client a **temporary signed link**; the client talks to storage **directly**.

```
1. Client → API:     "I want to upload report.pdf"      (API checks login + permission)
2. API  → Client:    pre-signed URL (10 min, one file, write only)
3. Client → Storage: uploads directly using that URL    (storage checks the signature)
4. Client → API:     "upload done" → API saves the DB row
```

Authorization still happens: at the **API before the URL is issued**, and the **storage checks the signature** (valid, not expired, right action, right path). Anyone holding the URL can use it until it expires, so keep expiry short and permission narrow.

```csharp
[Authorize]
[HttpPost("cases/{caseId}/upload-url")]
public async Task<IActionResult> GetUploadUrl(int caseId, string fileName)
{
    if (!await CanUserEditCase(User, caseId)) return Forbid();

    var blob = containerClient.GetBlobClient($"cases/{caseId}/{fileName}");
    var sasUri = blob.GenerateSasUri(BlobSasPermissions.Write, DateTimeOffset.UtcNow.AddMinutes(10));
    return Ok(new { uploadUrl = sasUri });
}
```

For **downloads**, generate a read-only URL so users download directly from storage (a CDN can cache it). AWS S3: `GetPreSignedURL(...)`.

Content checks (virus scan, file type) can't run while bytes bypass the API → do them **after** the upload (background job) or restrict size/content type in the URL (provider dependent). The client should also call the API after upload (or storage sends an event) so the `Attachments` row gets saved.

### Angular upload

```typescript
this.http.post<{ uploadUrl: string }>(`/api/cases/${caseId}/upload-url?fileName=${file.name}`, {})
  .subscribe(res => {
    this.http.put(res.uploadUrl, file, {
      headers: { 'x-ms-blob-type': 'BlockBlob' },   // Azure Blob only
      reportProgress: true, observe: 'events'
    }).subscribe(event => { /* progress */ });
    // then call your API: "upload done"
  });
```

### Multipart (chunked) upload
A 2 GB upload failing at 95% shouldn't restart from zero. Split into chunks, upload in parallel, retry only the failed chunk.

```csharp
await blob.UploadAsync(stream, new BlobUploadOptions
{
    TransferOptions = new StorageTransferOptions
    { MaximumConcurrency = 4, InitialTransferSize = 8 * 1024 * 1024 }
});
```

Link to CDN: CDNs offer the same idea (signed URLs and cookies) to protect cached private files.

## 4. CORS (learned along the way)

When Angular calls a **different domain** (the storage account or your API), the browser applies CORS.

- CORS is configured on the **server being called**: "browsers running JS from these origins may call me".
- It is **enforced by the browser only**. Postman, curl and other servers ignore it. It is **not API security**.
- For some simple requests the browser may still *send* the request and only block the page from *reading* the response. Requests with JSON or custom headers trigger a **preflight** (`OPTIONS`) first.
- Real protection: authentication (JWT), authorization (ownership checks), CSRF protection if using cookies, rate limiting.
- Don't use `AllowAnyOrigin()` in production; list real origins.

Two places to configure it:

```csharp
// 1. Your API
builder.Services.AddCors(o => o.AddPolicy("web", p => p
    .WithOrigins("https://app.mycompany.com", "http://localhost:4200")
    .WithMethods("GET", "POST", "PUT")
    .AllowAnyHeader()));
app.UseCors("web");
```

2. The **storage account / bucket** (Azure/AWS portal or IaC): allow origin `https://app.mycompany.com`, methods `PUT`/`GET`, headers `x-ms-blob-type`, `content-type`.

## 5. Interview One-Liners

- Files go in object storage (S3 / Blob); the DB keeps only the key/URL.
- Object storage is not a database: only get/put/delete a whole object by key.
- Pre-signed URL: API checks auth, then issues a short-lived signed link; the client uploads/downloads directly.
- Checks on file content happen after upload; the client or an event must tell the API the upload finished.
- Multipart upload = chunks in parallel, retry only failed chunks.
- CORS is enforced by the browser only, configured on the called server; it is not API security.
