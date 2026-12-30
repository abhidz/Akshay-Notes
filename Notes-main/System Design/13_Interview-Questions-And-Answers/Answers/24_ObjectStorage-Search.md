# 24. Object Storage and Search: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 24)
Notes: [16_Object-Storage](../../02_Database/16_Object-Storage.md), [17_Search](../../02_Database/17_Search.md)
Related notes used below: [Outbox pattern](../../07_Messaging/2_Outbox-Pattern.md), [Outbox: duplicate events and idempotent consumers](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md), [Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md), [CDN](../../03_Caching-And-CDN/28_CDN.md), [Security: CORS](../../05_Auth-And-Security/Security-Basics/05_CORS.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and real code in this repo.

**Honest state of your repo:** both notes say "concept only, not implemented in this repo". There is **no blob storage code and no Elasticsearch or Azure AI Search code** in the repo. What you do have, and can point at, is the machinery these designs depend on: the EF Core outbox with MassTransit, domain events, consumers, and an `ICaseReadService` read port that could move to a search index. Say: "I designed this on paper and built the sync backbone, the outbox, in the POC. I have not run Elasticsearch in production." If you have done it at work, add your real numbers.

---

## 1. 🔥 Users upload 500 MB files. Design the upload and download flow. Where do the bytes travel?

**Say it:**
"The bytes must not pass through my API. If they do, the API becomes a pipe: memory, bandwidth, threads and request timeouts all suffer, and 20 parallel uploads can take it down. So I use direct upload with a pre-signed URL. Step one, the client asks my API for an upload, sending file name, size and type. The API checks login and permission, validates size and type against a policy, creates an attachment row with status `Pending`, and returns a short-lived signed URL for one blob path with write-only permission. Step two, the client uploads straight to blob storage, in chunks for a 500 MB file, so a failure retries only one chunk. Step three, the client tells the API it is done, or the storage sends an event, and the API verifies the blob exists with the right size, then marks it `Uploaded` and queues a virus scan. The file is only downloadable when the scan says clean. For download, the API checks permission and returns a read-only signed URL with a short life, often through a CDN, so bytes flow from storage to the user, again not through the API. The database keeps only the blob key and metadata."

**Why it's true:**
- Bytes path: client to storage (upload), storage or CDN to client (download). API only handles small JSON requests.
- Chunking: S3 multipart upload has a minimum part size of 5 MiB, up to 10,000 parts. Azure uses blocks (`StageBlock` then `CommitBlockList`). The .NET SDK's `StorageTransferOptions` handles this and lets parallel chunks run.
- A pending row plus a cleanup job solves orphans: if the client never finishes, delete the blob and the row after, say, 24 hours. Blob lifecycle rules can do the blob side.
- Verify after upload. Never trust the client's "done": check blob size and, if needed, content hash.
- Resume: if the browser dies at 95 percent, committed chunks are kept. The client asks which blocks exist and sends the rest.
- Store files under a key you generate (`tenant/case/guid`), not the user's file name, to avoid path tricks and collisions. Keep the original name in the DB.
- Needs CORS configured on the storage account for the web origin (methods PUT, GET and the headers used).

```csharp
[Authorize]
[HttpPost("cases/{caseId:guid}/attachments")]
public async Task<IActionResult> StartUpload(Guid caseId, StartUploadRequest req, CancellationToken ct)
{
    if (!await _access.CanEditCaseAsync(User, caseId, ct)) return NotFound();
    if (req.Size is <= 0 or > 600L * 1024 * 1024) return Problem("Invalid size", statusCode: 400);
    if (!_allowedTypes.Contains(req.ContentType)) return Problem("Type not allowed", statusCode: 400);

    var blobKey = $"cases/{caseId}/{Guid.NewGuid()}";
    var attachment = new Attachment(caseId, req.FileName, blobKey, req.Size, AttachmentStatus.Pending);
    _db.Attachments.Add(attachment);
    await _db.SaveChangesAsync(ct);

    var blob = _container.GetBlobClient(blobKey);
    var sas = blob.GenerateSasUri(BlobSasPermissions.Create | BlobSasPermissions.Write, DateTimeOffset.UtcNow.AddMinutes(15));
    return Ok(new { attachment.Id, uploadUrl = sas });
}
```

**Trap:** *"What if the client uploads and never calls 'done'?"* → "That is why the row starts as Pending. A storage event or a cleanup job finds old Pending rows, deletes the blob and the row. Storage events also let me finalize without trusting the client."

**More:** [16_Object-Storage.md, section 3](../../02_Database/16_Object-Storage.md) (pre-signed flow, Angular upload, multipart). [28_CDN.md](../../03_Caching-And-CDN/28_CDN.md) (signed URLs and cookies for private cached files). No blob code in the repo, concept only.

---

## 2. Why not store files in the database, and when is it acceptable?

**Say it:**
"A database is built for small, structured, queryable rows. Files are big and opaque. If I store a 20 MB file per row, the database grows fast, backups and restores take hours, replicas must copy every byte, and storage is far more expensive than blob storage. Every download ties up a connection and memory in the database and the API, and big blobs push useful pages out of the buffer pool, so normal queries slow down. I store the file in object storage and keep a pointer in the database: key, size, content type, owner. It is acceptable to keep files in the database when they are small, say under about 1 MB, few in number, and I need a transaction that covers both the row and the file, or when the platform makes it easy, like SQL Server FILESTREAM or FileTable, which keep the bytes on the file system but under database control. Small icons, signatures or config blobs are fair examples."

**Why it's true:**
- Cost: object storage per GB is a fraction of the cost of premium database storage. It also has lifecycle tiers, hot to cool to archive.
- Operations: a 2 TB database full of PDFs makes restore time and failover time very long, which hurts your recovery objectives.
- Trade-off of leaving the DB: you lose atomicity. Two systems means the upload and the row can disagree. You need pending status, cleanup, and verification.
- If you must keep it in SQL Server, use `varbinary(max)` in a separate table, never `SELECT *` it, stream it with `SqlDataReader` and `CommandBehavior.SequentialAccess`, or use FILESTREAM.
- Security and compliance can change the answer: some regulated systems want files under the same backup and audit trail as data. Say it as a trade-off, not an absolute.

```csharp
// Pointer in DB, bytes in blob
public class Attachment
{
    public Guid Id { get; set; }
    public Guid CaseId { get; set; }
    public string FileName { get; set; } = null!;   // original name, display only
    public string BlobKey { get; set; } = null!;    // generated key
    public long Size { get; set; }
    public string ContentType { get; set; } = null!;
    public AttachmentStatus Status { get; set; }    // Pending, Scanning, Clean, Rejected
}
```

**Trap:** *"Backups: if the DB only has pointers, how do I restore consistently?"* → "Turn on blob versioning and soft delete, and replicate the storage account. A DB restore to a time point may reference blobs created later or deleted earlier, so I never hard-delete quickly and I keep a retention window."

**More:** [16_Object-Storage.md, sections 1 and 2](../../02_Database/16_Object-Storage.md). No code in the repo for this.

---

## 3. What is a pre-signed URL, what are its risks, and how do you limit them?

**Say it:**
"A pre-signed URL is a normal storage URL with a signature added, created by my API using a secret or identity the client does not have. The signature says: this exact action, on this exact object, until this time. The storage checks the signature itself, so the client talks to storage directly and I still control access, because I only issue the URL after my own authorization check. The risk is that the URL is a bearer credential: anyone who holds it can use it until it expires. It can leak through logs, browser history, referrer headers or chat. So I keep the lifetime short, 5 to 15 minutes, scope it to one object and one action, issue upload URLs as write-only and download URLs as read-only, never log the full URL, and serve downloads with `Content-Disposition: attachment` and `nosniff`. On Azure I prefer a user delegation SAS, signed with Entra ID credentials, over an account-key SAS, so there is no long-lived key to leak, and I can revoke by deleting the delegation key. I also restrict by IP when the client network is known."

**Why it's true:**
- Authorization happens twice: my API before issuing, storage on every use.
- The signature covers path, permission and expiry. Change any, and it fails.
- S3: a pre-signed PUT can sign headers such as `Content-Type`, so the client must send the same one. Size limits are possible with a pre-signed POST policy (`content-length-range`). Azure SAS has no size limit in the token itself, so I check the size after upload.
- Revocation is the weak point. Short life is the main control. Azure service SAS can be tied to a stored access policy, which can be revoked. Verify the options for your provider.
- Do not make the container public to "make it easier". That removes every control.
- Log who asked for the URL (user, blob, time) in my API, since storage logs show only the signature.
- CDN signed URLs or cookies protect cached private content with the same idea.

```csharp
var delegationKey = await _blobService.GetUserDelegationKeyAsync(DateTimeOffset.UtcNow, DateTimeOffset.UtcNow.AddMinutes(30), ct);

var sas = new BlobSasBuilder(BlobSasPermissions.Read, DateTimeOffset.UtcNow.AddMinutes(10))
{
    BlobContainerName = "attachments",
    BlobName = blobKey,
    Resource = "b",
    ContentDisposition = "attachment; filename=\"report.pdf\""
};
var uri = new BlobUriBuilder(blobClient.Uri) { Sas = sas.ToSasQueryParameters(delegationKey.Value, accountName) }.ToUri();
```

**Trap:** *"The user copies the link and sends it to a friend. What now?"* → "It works until it expires. That is why it is short, read-only and for one object. For highly sensitive files I do not give a URL at all and stream through an authorised endpoint with audit."

**More:** [16_Object-Storage.md, section 3](../../02_Database/16_Object-Storage.md) ("anyone holding the URL can use it until it expires"), [05_CORS.md](../../05_Auth-And-Security/Security-Basics/05_CORS.md). Concept only.

---

## 4. How do you scan uploaded files for malware or validate type and size?

**Say it:**
"I do it in layers, because bytes bypass my API. Before upload, the API checks declared size and an allow-list of extensions and content types, and issues a URL for that one blob. After upload, I do not trust the file. A storage event triggers a worker that downloads the file, or reads its first bytes, and checks the real type by magic number, not the extension or the `Content-Type` header, because both are client-controlled. It checks the real size, and runs a malware scan, with Microsoft Defender for Storage or ClamAV, or a vendor API. The upload goes into a quarantine container, and only clean files move or are marked as available. Until the scan passes, the file cannot be downloaded or shared. Infected or invalid files are deleted, the user is told, and I log the event. For images I also re-encode them, which strips embedded payloads, and for PDFs and Office files I consider content disarm and reconstruction if the risk is high."

**Why it's true:**
- Defence list: size limit, type allow-list, magic-number check, malware scan, quarantine, no execute permissions, random storage name, `nosniff` and `attachment` on download, separate domain for user content so a script cannot touch my app's cookies.
- Zip bombs and decompression: limit uncompressed size and nesting when you extract archives.
- Do not put user files in the same origin as the app. A user-uploaded HTML file served from my origin is XSS.
- Scan is asynchronous, so the state machine matters: Pending, Uploaded, Scanning, Clean or Rejected. The UI shows "processing".
- Failure mode: scanner is down. Files stay in Scanning, the retry and dead-letter queue handle it, and an alert fires if the queue grows. Never default to "treat as clean".
- Idempotent scan consumer, since events are delivered at least once.

```csharp
public sealed class BlobUploadedConsumer : IConsumer<BlobUploaded>
{
    public async Task Consume(ConsumeContext<BlobUploaded> ctx)
    {
        var att = await _db.Attachments.FindAsync([ctx.Message.AttachmentId], ctx.CancellationToken);
        if (att is null || att.Status != AttachmentStatus.Pending) return;          // idempotent

        await using var stream = await _blobs.OpenReadAsync(att.BlobKey, ctx.CancellationToken);
        var header = new byte[8];
        await stream.ReadExactlyAsync(header, ctx.CancellationToken);
        if (!MagicNumbers.Matches(att.ContentType, header)) { await Reject(att, "Type mismatch"); return; }

        var verdict = await _scanner.ScanAsync(att.BlobKey, ctx.CancellationToken);
        att.Status = verdict.IsClean ? AttachmentStatus.Clean : AttachmentStatus.Rejected;
        await _db.SaveChangesAsync(ctx.CancellationToken);
    }
}
```

**Trap:** *"Why not scan before the upload finishes?"* → "With direct-to-storage upload the bytes never touch my code. I could proxy small files through the API and scan inline, but for large files the async quarantine pattern scales better."

**More:** [16_Object-Storage.md](../../02_Database/16_Object-Storage.md) ("Content checks cannot run while bytes bypass the API, do them after the upload"), [3_Outbox-Pattern-Duplicate-Events.md](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (idempotent consumers). Code: [NotificationService CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs) shows the `IConsumer<T>` shape this scan consumer would use.

---

## 5. How does an inverted index make search fast?

**Say it:**
"A normal table is document to words: to find 'refund' I must read every row. An inverted index flips it: word to list of documents, like the index at the back of a book. Each word, after cleaning, points to a sorted list of document ids. To search 'refund delayed' I look up both words and intersect the two lists, which is a fast merge, not a scan. Before indexing, text goes through an analyzer: lowercase, split into tokens, remove punctuation and stop words, and stem so 'refunds' and 'refunded' become 'refund'. The same analyzer runs on the query, so they match. Results are then ranked with BM25, which scores a document higher when the term appears often in it, and rarer terms count more than common ones, with a length adjustment. That is what Lucene, Elasticsearch and OpenSearch do. SQL `LIKE '%refund%'` cannot use a normal index because of the leading wildcard, so it scans every row."

**Why it's true:**
- Lookup cost depends on the number of matching documents, not the table size. That is why it stays fast at 50 million documents.
- Posting lists are compressed and sorted, so intersection is cheap. Positions can be stored for phrase search.
- Index time vs query time analysis must match, or searches miss. Different analyzers for different fields is a common source of "why does it not find it" bugs.
- Cost: indexing is more work than a plain insert, the index uses disk, and updates are not in place. Lucene writes immutable segments and merges them in the background. A new document becomes searchable after a refresh, one second by default in Elasticsearch, so search is near real time, not instant.
- Elasticsearch splits an index into shards over nodes. A query runs on all shards and merges the top results. Replicas give availability and read capacity.

```text
Case 1: "refund delayed"             refund  -> [1, 2, 3]
Case 2: "shipping delayed refund"    delayed -> [1, 2]
Case 3: "refund approved"            query "refund delayed" -> [1,2,3] AND [1,2] = [1,2]
```

**Trap:** *"Why not just add an index on the Description column in SQL Server?"* → "A B-tree index sorts whole values, so it helps `=` and prefix `LIKE 'abc%'`. It cannot find a word in the middle of text. For that I need full-text indexing, which is an inverted index too."

**More:** [17_Search.md, sections 2 to 4](../../02_Database/17_Search.md), [1_Clustered-vs-NonClustered-Index.md](../../02_Database/1_Clustered-vs-NonClustered-Index.md) (SARGability, why a leading wildcard scans). Concept only.

---

## 6. 🔥 Add search to an existing SQL-backed product. Do you use `LIKE`, SQL full-text, or Elasticsearch? How do you keep the search index in sync?

**Say it:**
"I decide by what users need and how much data I have. `LIKE '%x%'` is fine only for tiny tables or an admin screen, because it scans every row, has no ranking and no typo tolerance. If the product needs a simple keyword search on moderate data, and the data is already in SQL Server, I start with SQL Server full-text search. It is built in, has no sync problem, handles stemming and word forms, and I can ship it fast. If search is a core feature, I need relevance tuning, typo tolerance, autocomplete, facets, or the data is large, I use Elasticsearch, OpenSearch or Azure AI Search. The price is a second system to run, and the index becomes a copy that must stay in sync. SQL stays the source of truth. I keep it in sync with the outbox pattern: when a case is saved, the same transaction writes an outbox message, a consumer reads the message and indexes the document. Or I use change data capture. The index is eventually consistent, a second or two of delay, so I design the UI for it, and I can always rebuild it from SQL."

**Why it's true:**
- Start with the simplest thing that meets the requirement. Many products never need Elasticsearch.
- Dual write is the trap: writing to SQL and Elasticsearch in the same request means one can succeed and the other fail, and they drift apart. The outbox removes that by making the SQL transaction the single source.
- Make the indexer idempotent: use the document id as the key and the SQL `rowversion` as an external version, so a late or duplicate event cannot overwrite a newer document.
- Handle deletes explicitly. A deleted row must send a delete event or the index keeps ghosts.
- Failure modes: consumer down (events wait in the queue, the index lags), poison message (dead-letter queue and alert), mapping change (needs reindex, see Q9).
- What to measure: index lag (time from commit to searchable), queue depth, indexing error rate, search p95, and a periodic count or checksum comparison between SQL and the index.
- Read-your-writes: after creating a case, the user may search and not see it. Fix in the UI, for example show the item locally, or read by id from SQL after a create.

| Option | Use when | Cost |
| --- | --- | --- |
| `LIKE` | Small data, internal screen | Full scan, no ranking |
| SQL full-text | Simple keyword search, moderate data | Limited relevance, scales with the DB |
| Elasticsearch / Azure AI Search | Core feature, rich relevance, big data | New system, sync, eventual consistency |

```csharp
// SQL Server full-text (needs a full-text index on Cases(Description))
var cases = await _db.Cases
    .Where(c => EF.Functions.Contains(c.Description, "refund"))   // or FreeText
    .ToListAsync(ct);

// Sync via outbox: consumer indexes into Elasticsearch
public class CaseChangedConsumer : IConsumer<CaseChanged>
{
    public async Task Consume(ConsumeContext<CaseChanged> ctx) =>
        await _es.IndexAsync(ToDoc(ctx.Message), i => i
            .Index("cases").Id(ctx.Message.CaseId)
            .VersionType(VersionType.External).Version(ctx.Message.RowVersion),   // verify API shape for your client version
            ctx.CancellationToken);
}
```

**Trap:** *"Why not write to both in the controller? It is simpler."* → "Because there is no transaction across SQL and Elasticsearch. One write will fail some day, and the two drift. The outbox makes one write the truth and the other a retryable consequence."

**More:** [17_Search.md, sections 5 and 6](../../02_Database/17_Search.md), [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md), [3_Outbox-Pattern-Duplicate-Events.md](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md). Code (the sync backbone you actually built): [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (EF outbox with `UseBusOutbox`), [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs) (publishes `CaseCreatedEvent`), [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (the read port a search-backed implementation would replace).

---

## 7. Search results must respect each user's permissions. How?

**Say it:**
"Search is the place where access control bugs leak the most data, because the search engine knows nothing about my authorization rules unless I give it. I have two approaches. First, security filtering at query time: each indexed document stores the access info, like `tenantId`, `ownerId`, `teamIds` or `allowedGroups`. On every search, the API adds a mandatory filter built from the caller's token, so the engine only returns documents the user may see. The filter is applied by the server, never by the client. Second, post-filtering: search, then check each hit against the database. It is simple and always accurate, but it breaks paging and counts, since pages can come back half empty, so I use it only as a safety net or for small result sets. For multi-tenant systems I use a tenant filter on every query, or a separate index or alias per tenant for strong isolation. When permissions change, the index must change too, so permission changes are events that reindex the affected documents. Also, I never return snippets, counts or facets that reveal hidden documents."

**Why it's true:**
- Filters (`bool.filter`) in Elasticsearch are cacheable and do not affect scoring, so they are cheap. Keep the security filter in the filter context, not in `must`.
- Counts and aggregations also leak. If a facet says "12 results in HR" and the user cannot see HR, that is information disclosure. Apply the filter to the aggregations too, which a top-level filter does.
- Permission changes are the hard part. If the ACL list is copied into each document, removing a user from a group means updating many documents. Either keep group ids (small, change rarely) instead of user ids, or accept a short lag and add the post-filter as a safety net.
- Stale permission window is a business decision: some data (legal hold, HR) needs near-zero lag, others can accept seconds.
- Document-level security features exist in the commercial tiers of Elasticsearch and in Azure AI Search via security filters. Verify what your product and license offer.
- Test it like IDOR: an automated test logs in as user A and searches for a unique word that only exists in user B's document.

```csharp
var response = await _es.SearchAsync<CaseDoc>(s => s
    .Index("cases")
    .Query(q => q.Bool(b => b
        .Must(m => m.Match(x => x.Field(f => f.Description).Query(term)))
        .Filter(
            f => f.Term(t => t.Field(x => x.TenantId).Value(_user.TenantId)),                // always
            f => f.Terms(t => t.Field(x => x.AllowedGroups).Terms(_user.GroupIds)))))        // from the token
    .Size(20), ct);
```

**Trap:** *"Why not filter on the client?"* → "The client is the attacker. Any filter that lives in client code is a suggestion, so the server builds the filter from the token."

**More:** [01_Broken-Access-Control.md](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md), [15_Multi-Tenancy.md](../../02_Database/15_Multi-Tenancy.md) (tenant filter models), [17_Search.md](../../02_Database/17_Search.md). Code: [CaseOwnerHandler.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Auth/CaseOwnerHandler.cs) (the owner-or-admin rule your search filter must mirror).

---

## 8. Relevance, typo tolerance and autocomplete: what do you configure?

**Say it:**
"Relevance starts with the analyzer: lowercase, stemming, stop words, and synonyms for domain terms. The default scoring is BM25, and I tune it with field boosts, like title counts more than description, with recency or popularity boosts through a function score, and with a test set of real queries that I check after every change. I measure relevance, not guess it. Typo tolerance uses fuzzy matching, which allows a few edits depending on word length. In Elasticsearch it is `fuzziness: AUTO`, with a minimum prefix length so short words do not explode into noise. Autocomplete is a different job from search. I index an extra field with edge n-grams, so 'ref' matches 'refund', or use the completion suggester, which is faster but more rigid. I keep it fast with a small result size and a minimum of two or three typed characters, and debounce on the client. I also handle exact matches and IDs separately, because a user pasting a case number wants that case first."

**Why it's true:**
- Analyzer choice is the biggest lever. Wrong analyzer means a correct word never matches.
- Fuzzy is costly if overused. Limit it to fields where typos matter, and prefer exact or phrase matches to rank above fuzzy ones.
- Edge n-grams make the index larger, so apply them to one or two fields, not all.
- Synonyms: maintain them as a reviewed list. Query-time synonyms are easier to update. Index-time synonyms need a reindex.
- Language-specific analyzers matter for non-English text. Check the languages of your users.
- Evaluate with a judged list of queries and measure whether the expected results appear in the top 3 or 10. Use "zero results" and "no click" rates from the logs to find problems.
- Highlighting and "did you mean" suggestions are cheap wins.

```csharp
// Mapping sketch: one field for search, one for autocomplete (edge n-gram analyzer defined in index settings)
var q = new BoolQuery
{
    Should =
    [
        new TermQuery { Field = "caseNumber", Value = term, Boost = 10 },                          // exact id first
        new MultiMatchQuery { Query = term, Fields = new[] { "title^3", "description" },
                              Fuzziness = new Fuzziness("AUTO"), PrefixLength = 2 }                  // typo tolerant
    ],
    MinimumShouldMatch = 1
};
```

**Trap:** *"Search returns the right thing but ranks it 15th. Where do you look?"* → "At the analysis of that field, the boosts, and use the `explain` API to see the score breakdown. Then I add that query to my judged test set so it never regresses."

**More:** [17_Search.md, sections 3 and 4](../../02_Database/17_Search.md) (tokenization, BM25, fuzzy, stemming). Concept only. Syntax for the Elastic .NET client changes between major versions, so verify the exact types for the version you use.

---

## 9. 🧠 The search index is out of sync with the database. How do you rebuild it with no downtime?

**Say it:**
"I never rebuild in place. I build a new index next to the old one and swap with an alias. My application always searches an alias, like `cases`, never a physical index name. To rebuild, I create `cases_v2` with the new mapping, then run a backfill job that reads SQL in batches by primary key and bulk-indexes into `cases_v2`, while the live system keeps serving from `cases_v1`. While that runs, new changes must not be lost: I either dual-publish changes to both indexes from the outbox consumer, or I record the start time or the outbox position before the backfill and replay the changes after it. When the new index has caught up, I verify counts and a sample of documents, then switch the alias to `cases_v2` in one atomic call. I keep `cases_v1` for a while for rollback, then delete it. Using the SQL `rowversion` as an external version means a late event cannot overwrite newer data, so replays are safe."

**Why it's true:**
- Alias swap is atomic: a single `_aliases` request removes the old and adds the new, so readers never see a gap.
- Backfill reads by keyset on the primary key, in batches of a few thousand, to avoid long locks or big offsets. Use `NOLOCK` carefully or snapshot isolation, and read from a replica to keep the primary healthy.
- Throttle the backfill. Bulk indexing can overload the cluster and hurt live search. Disable replicas and set a larger refresh interval during the load, then restore them (a common Elasticsearch bulk load practice, verify for your version).
- Detect drift before users do: a scheduled job compares counts and a checksum per bucket (for example per day of `CreatedAt`) between SQL and the index, and alerts when they differ. Repair only the buckets that differ.
- Reindex is also the answer for mapping changes, analyzer changes and engine upgrades. Plan it as a normal operation, not an emergency.
- Elasticsearch has a `_reindex` API to copy from one index to another, which is useful for mapping changes, but when the cause is drift from SQL, the source must be SQL, since the old index is the thing that is wrong.
- Index lag metric (commit to searchable) is the early warning that something is stuck.

```csharp
// Backfill in keyset batches from SQL, bulk index into the new physical index
Guid? lastId = null;
while (true)
{
    var batch = await _db.Cases.AsNoTracking()
        .Where(c => lastId == null || c.Id.CompareTo(lastId.Value) > 0)
        .OrderBy(c => c.Id).Take(2000)
        .Select(c => new CaseDoc(c.Id, c.Name, c.CreatedAt))
        .ToListAsync(ct);
    if (batch.Count == 0) break;

    await _es.BulkAsync(b => b.Index("cases_v2").IndexMany(batch), ct);
    lastId = batch[^1].Id;
}

// Atomic swap: readers always use the alias "cases"
await _es.Indices.UpdateAliasesAsync(a => a
    .Actions(x => x.Remove(r => r.Index("cases_v1").Alias("cases")),
             x => x.Add(ad => ad.Index("cases_v2").Alias("cases"))), ct);
```

**Trap:** *"During the backfill someone updates a case. Is it lost?"* → "Not if the live consumer indexes into both indexes during the rebuild, or I replay the outbox from the recorded position afterwards. External versioning with rowversion makes the replay safe and in order."

**More:** [17_Search.md, section 5 (keeping search in sync)](../../02_Database/17_Search.md), [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md), [5_Error-Queue-And-Retry.md](../../07_Messaging/5_Error-Queue-And-Retry.md) (replaying from the error queue), [5_Concurrency-Rowversion.md](../../02_Database/5_Concurrency-Rowversion.md), [7_Pagination-Offset-vs-Keyset.md](../../02_Database/7_Pagination-Offset-vs-Keyset.md) (keyset batching). Code: [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs) and [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (domain events plus outbox: the change feed that a dual-index consumer would read).

---

### Quick recall
Bytes never through the API: API authorises and signs, client uploads direct to blob in chunks, API verifies, scan in quarantine, download by short read-only URL or CDN. DB holds pointer, not file (size, cost, backups), small exceptions or FILESTREAM. Pre-signed URL is a bearer credential: short life, one object, one action, user delegation SAS, never log it. Validate by magic number, scan async, quarantine, separate domain. Inverted index is word to docs, analyzer, BM25, near real time. Pick LIKE, then SQL full-text, then Elasticsearch by need; sync with outbox, not dual write, idempotent with rowversion. Search permissions: server-built filter from the token, apply to facets, reindex on permission change. Relevance: analyzer, boosts, fuzzy with prefix length, edge n-gram autocomplete, judged queries. Rebuild: new index, backfill by keyset, catch up, alias swap, keep old for rollback, drift check job.

Next: Topic 25, Concurrency and Multithreading in .NET.
