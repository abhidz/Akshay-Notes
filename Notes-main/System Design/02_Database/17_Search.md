# Search (Inverted Index, Elasticsearch)

Concept note (theory + interview prep). Follows [16_Object-Storage.md](16_Object-Storage.md).
Search is independent of object storage. They connect only when searching inside file contents (see section 7).

---

## 1. What this topic is and why learn it

A user types a word or sentence in a search box (like Google) and the app shows matching records.

```
Search box: "refund delayed"
Results:    Case 12: "Customer asked for refund, shipping delayed"
            Case 87: "Refund delayed by bank"
```

Why it matters: "design search for X" is a common system design question, and many products (support tools, e-commerce, document apps) need a real search box. Interviews ask why `LIKE '%word%'` is slow and what to use instead.

## 2. Problem

```sql
SELECT * FROM Cases WHERE Description LIKE '%refund%';
```

- Leading wildcard → non-SARGable → **full table scan** (reads every row; very slow at 50M rows).
- No **relevance** ranking (can't tell which result is best).
- No **typo tolerance, stemming or synonyms** ("refunded" won't match "refund").

## 3. Solution: inverted index

Store **word → documents** (like the index at the back of a book) instead of "document → words".

```
Case 1: "refund delayed"
Case 2: "shipping delayed refund"
Case 3: "refund approved"

  refund   → [1, 2, 3]
  delayed  → [1, 2]
  shipping → [2]
  approved → [3]
```

Search "refund delayed": look up each word, intersect the lists → cases 1 and 2. A lookup, not a scan.

### Tokenization
Text is broken into tokens and normalized before indexing:

```
"Refunds were DELAYED!"  →  [refund, were, delay]   (lowercase, strip punctuation, stemming)
```

### Relevance
Results are ranked (**TF-IDF / BM25**): a word appearing often in this document scores higher; a word that is rare overall ("shipping") counts more than a common one ("the").

## 4. Elasticsearch / OpenSearch

Search server built on inverted indexes (Lucene).

```csharp
// Elastic.Clients.Elasticsearch
var response = await client.SearchAsync<CaseDoc>(s => s
    .Index("cases")
    .Query(q => q.Match(m => m.Field(f => f.Description).Query("refund delayed")))
    .Size(20));
```

### Elasticsearch in plain words

A **separate server** (like Redis or SQL Server) specialised for fast text search, built on **Lucene** (which provides the inverted index). Talk to it over HTTP/JSON: `POST /cases/_doc/1` stores a document, `POST /cases/_search` searches.

| Elasticsearch | SQL equivalent |
|---|---|
| **Index** (`cases`) | Table |
| **Document** (JSON object) | Row |
| **Field** | Column |
| **Shard** | A slice of the index on one server |

```json
{ "id": 1, "status": "Open", "description": "refund delayed", "customerName": "Ravi" }
```

A document is a JSON object you chose to copy into it, not your whole DB.

Scaling: an index is split into **shards** over several servers, each with **replicas**. A search runs on all shards in parallel and merges results. More data → add servers; a server fails → replicas keep it available.

Good at: text search (ranking, typo tolerance via `fuzzy`, stemming, synonyms); filters and aggregations (search "refund", only Status = Open, count by customer); logs and analytics (the "ELK stack": Elasticsearch, Logstash, Kibana).

```csharp
var result = await client.SearchAsync<CaseDoc>(s => s
    .Index("cases")
    .Query(q => q.Bool(b => b
        .Must(m => m.Match(x => x.Field(f => f.Description).Query("refund")))   // text search
        .Filter(f => f.Term(t => t.Field(x => x.Status).Value("Open")))))        // exact filter
    .Size(20));
```

NOT: your main database (no real transactions, eventual consistency only), and not for money, orders or anything that must be exactly right. If the index is lost or wrong, **rebuild it from SQL**.

Indexing is automatic: when you index a document, Elasticsearch tokenizes, normalizes (lowercase, stemming) and adds the words to the inverted index. But it does **not** know when SQL changes, so you must send changes (section 5).

## 5. Keeping search in sync with the DB

SQL Server stays the **source of truth**. The search index is a **copy** built for searching.

```
Case saved in SQL → event → consumer → index into Elasticsearch
```

- **Outbox pattern** (already in this repo): the case-saved event triggers indexing.
- **CDC (change data capture):** the DB's change log feeds the index.

```csharp
public class CaseUpdatedConsumer : IConsumer<CaseUpdated>
{
    public async Task Consume(ConsumeContext<CaseUpdated> ctx)
        => await client.IndexAsync(ToDoc(ctx.Message), i => i.Index("cases").Id(ctx.Message.Id));
}
```

## 6. SQL full-text vs a search store

| | SQL Server full-text | Elasticsearch |
|---|---|---|
| Setup | Built into the DB, **simple** | Separate system to run |
| Relevance, typos, synonyms | Basic | **Strong** |
| Scale | Limited by the DB | Scales out |
| Sync needed | No | **Yes** |
| Use when | Simple search, moderate data | Rich search, big data, search is a key feature |

Trade-offs: fast, relevant, flexible search at scale; another system to run; **eventually consistent** (a new case may take a second or two to become searchable); never the source of truth. Many apps never need Elasticsearch.

## 7. Searching inside files (PDF, Word, images)

Blob storage and SQL **cannot look inside a PDF** (just bytes). To search file content, **extract the text first**, then index that text.

```
1. User uploads report.pdf → stored in Blob Storage
2. Background job downloads it → extracts the text
3. Extracted text is indexed in Elasticsearch / Azure AI Search (with CaseId + blob key)
4. User searches "refund" → search finds matching text → returns CaseId + file
```

| File type | Extraction method |
|---|---|
| Text-based PDF, Word, Excel | Parser library (Apache Tika, iText, PdfPig) |
| **Scanned** PDF or image | **OCR** (Azure AI Document Intelligence, AWS Textract, Tesseract) |

```csharp
public class AttachmentUploadedConsumer : IConsumer<AttachmentUploaded>
{
    public async Task Consume(ConsumeContext<AttachmentUploaded> ctx)
    {
        var stream = await blobService.DownloadAsync(ctx.Message.BlobKey);

        using var pdf = PdfDocument.Open(stream);                    // PdfPig library
        var text = string.Join(" ", pdf.GetPages().Select(p => p.Text));

        await searchClient.IndexAsync(new AttachmentDoc
        {
            CaseId = ctx.Message.CaseId,
            FileName = ctx.Message.FileName,
            Content = text                                           // searchable now
        });
    }
}
```

Some tools do it for you: Azure AI Search can pull from Blob Storage and extract text; Elasticsearch has an ingest attachment feature.

Trade-offs: extraction costs time and compute (OCR is slow and imperfect); run it in the **background** (search is eventually consistent); extra storage and a bigger index; only worth it when users really need to find a case by what is inside the file.
The file stays in blob storage; the **text** goes into the search index.

## 8. Interview One-Liners

- `LIKE '%word%'` scans every row. An inverted index (word → documents) makes search a lookup.
- Elasticsearch = Lucene-based search server; ranks by relevance (BM25), handles stemming and typos.
- SQL stays the source of truth; the search index is a copy, synced via outbox or CDC; eventually consistent.
- SQL full-text for simple search, Elasticsearch when search is a core feature.
- Searching file content = extract text (parser / OCR) in a background job, index the text.
