# SQL vs NoSQL

Concept note (theory + interview prep). Follows [10_Redis-Eviction-HotKey-BigKey.md](../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md).
Related: [../19_CAP-Theorem.md](../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md), [../16_Database-Sharding.md](16_Database-Sharding.md).

---

## 0. What "trade-off" means

You can't get everything. When you gain one good thing you usually lose something else. A trade-off = what you give up to get what you want.
Example: SQL gains correctness (ACID, joins) and gives up easy scaling across many servers.
In interviews: "it depends, here is the trade-off" = "this option gives X, but costs Y."

## 1. Relational model, joins, ACID

Data lives in **tables** linked by keys. Each fact is stored **once**.

```
Customers: Id | Name            Orders: Id | CustomerId | Total
           1  | Ravi                    10 | 1          | 500
```

**Joins** combine tables at query time:

```sql
SELECT c.Name, o.Total FROM Orders o JOIN Customers c ON c.Id = o.CustomerId;
```
```csharp
var rows = await db.Orders.Select(o => new { o.Customer.Name, o.Total }).ToListAsync();
```

- Benefit: no duplicated data, any question can be asked later.
- Cost: joins get expensive on huge tables and hard when data is split across servers.

**ACID** (transfer ₹100 from A to B):

| Letter | Meaning | Example |
|---|---|---|
| **A**tomicity | All steps or none | Debit and credit both succeed or both undone |
| **C**onsistency | Rules always hold | Constraints / FKs never broken |
| **I**solation | Concurrent transactions don't see half-done work | Isolation levels |
| **D**urability | Committed data survives a crash | Power cut after `COMMIT` → still there |

```csharp
await using var tx = await db.Database.BeginTransactionAsync();
accountA.Balance -= 100;
accountB.Balance += 100;
await db.SaveChangesAsync();
await tx.CommitAsync();
```

## 2. Schema flexibility vs integrity

| | Fixed schema (SQL) | Flexible schema (NoSQL) |
|---|---|---|
| Bad data | Blocked by the DB | Your **app code** must check |
| Changing structure | Migration, slower | Easy, write new fields |
| Messy data over time | Rare | Common (old and new shapes mixed) |
| Best when | Shape well known, correctness matters | Shape changes often or varies |

"Schemaless" does not mean no schema. The schema lives in **your code**, not the DB, and you carry the risk of inconsistent data.

## 3. The 4 NoSQL types

| Type | Idea | Examples | Use for |
|---|---|---|---|
| **Key-value** | `key → value` | Redis, DynamoDB (basic) | Cache, sessions, counters |
| **Document** | Whole object as JSON, related data embedded | MongoDB, Cosmos DB, DynamoDB | Catalogs, profiles |
| **Wide-column** | Partitioned rows, many columns, huge write volume | Cassandra, HBase | Time-series, logs, IoT, chat history |
| **Graph** | Nodes + relationships | Neo4j | Social, recommendations, fraud |

```csharp
// Key-value (Redis)
await db.StringSetAsync("session:abc", json, TimeSpan.FromMinutes(30));

// Document (MongoDB)
public class Order { public string Id { get; set; } public List<Item> Items { get; set; } }
await collection.InsertOneAsync(order);
```

**S3 / Azure Blob are NOT NoSQL databases.** They are **object storage** for files (get/put/delete a whole file by key, no queries). Case data → SQL DB. Case attachments → blob storage, with only the file key/URL saved in the DB.

## 4. Scaling, partition key, hot partition

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | Bigger machine | More machines, each holds part of the data |
| Limit | Hardware ceiling, expensive | Almost unlimited |
| Complexity | Simple | Harder (data is split) |

- **SQL Server**: traditionally vertical. Sharding is possible but you build it; cross-shard joins/transactions are painful.
- **NoSQL**: designed horizontal from day one; gives up joins and multi-row transactions to make that easy.
- Real reason to pick NoSQL: **scale**, not "SQL is bad".

**Partition key** = the DB hashes it to pick the server that stores the item.

```csharp
// Cosmos DB
var container = await db.CreateContainerIfNotExistsAsync("Orders", "/customerId");
var order = await container.ReadItemAsync<Order>(id, new PartitionKey(customerId)); // goes to ONE server
```

A query **without** the partition key must ask **all servers** (slow, expensive).

**Hot partition**: one key value gets far more traffic than others → its server is overloaded, others idle. More servers don't help (same story as Redis hot key).

| Key | Result |
|---|---|
| `customerId` (many values, even traffic) | Good |
| `country` (India dominates) | Hot partition |
| `date` (everyone writes to today) | Hot partition |

Rule: pick a key with **many distinct values**, **even traffic**, and one your queries usually filter by.

## 5. Consistency and BASE

NoSQL keeps **replicas** on several servers. After a write, copies aren't updated at the same instant.

- **Strong consistency:** after a write succeeds, every read sees the new value. Slower, may refuse requests during a network problem (**CP**). SQL Server single node is strong by default.
- **Eventual consistency:** copies catch up soon (ms). A read in the window may be old. Faster, always available (**AP**). App must tolerate it.

```csharp
// DynamoDB: choose per read
var strong   = new GetItemRequest { ConsistentRead = true  };  // fresh, slower, costs more
var eventual = new GetItemRequest { ConsistentRead = false };  // default: fast, maybe stale
```

| Data | Needed |
|---|---|
| Bank balance, stock at checkout | Strong |
| Likes / view count, social feed | Eventual is fine |
| User sees their own just-made change | Strong (or "read your own writes") |

**BASE:** **B**asically **A**vailable (keeps answering when parts fail), **S**oft state (data may change as copies sync), **E**ventual consistency.
ACID = correctness first. BASE = availability and scale first.

The three letters describe **one situation** from three angles. Example: a "likes" counter stored on 3 servers; Server 3 loses its network for a while; someone clicks Like.

| Letter | Question it answers | In the scenario |
|---|---|---|
| **B**asically Available | Does the system still **respond**? | Yes. Servers 1 and 2 keep answering. The user never gets an error. |
| **S**oft state | Can data **change without anyone writing**? | Yes. Server 3 shows 100 while others show 101, and updates itself when it reconnects. |
| **E**ventual consistency | Will it become **correct at the end**? | Yes. After Server 3 syncs, all three show 101. |

One line each:
- Basically Available = the system stays up (it answers).
- Soft state = data may be temporarily different between servers.
- Eventual consistency = the difference goes away after a while.

```csharp
await db.StringIncrementAsync("likes:post1");        // write goes to one server
var n = await replica.StringGetAsync("likes:post1"); // always answers; may be 100 for a moment; later 101 everywhere
```

Soft state and eventual consistency are very close. The key interview idea: **eventual consistency + availability over strict correctness**. "BASE = available, temporarily different, eventually same."

## 6. Decision rules, polyglot persistence, interview answer

### Decision rules

| Need | Choose |
|---|---|
| Money, orders, relationships, ad-hoc queries, transactions | **SQL** |
| Huge scale, simple access by key, flexible/changing shape | **NoSQL** (document, wide-column) |
| Sub-ms lookups, cache, sessions | **Key-value (Redis)** |
| Relationships as the main query | Graph |
| Files | Object storage (S3 / Blob) |

Default: **start with SQL**. Move parts to NoSQL only when you hit a real scaling or shape problem. (Case Management uses SQL Server: relational data, transactions, joins, moderate scale.)

### Polyglot persistence
Use **several databases**, each for what it is best at:

```
Case data, orders      → SQL Server        (ACID, joins)
Hot reads              → Redis             (cache)
Attachments            → S3 / Blob         (files)
Search                 → Elasticsearch     (full-text)
Activity feed / events → Cassandra / Cosmos(huge writes)
```

Trade-off: more systems to run, and data must be kept in sync between them (outbox / CDC).

### Interview answer (short)
"I'd default to SQL because we need transactions and relationships. I'd pick NoSQL only for a specific need like very high write scale or flexible schema, accepting eventual consistency and no joins. In practice I'd use both: SQL as the source of truth, Redis for cache, blob storage for files."

## 7. Interview One-Liners

- SQL = ACID, joins, fixed schema, scales vertically (sharding is manual).
- NoSQL = horizontal scale, flexible schema, usually eventual consistency, no joins. Gives up correctness features for scale.
- Four types: key-value, document, wide-column, graph.
- Partition key decides placement. Bad key → hot partition. Query without it → all servers.
- ACID vs BASE = correctness first vs availability first.
- S3 / Blob are object storage, not NoSQL databases.
- Start with SQL, add NoSQL for a specific need (polyglot).
