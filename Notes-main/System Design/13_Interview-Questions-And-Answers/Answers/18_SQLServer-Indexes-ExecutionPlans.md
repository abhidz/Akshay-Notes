# 18. SQL Server Depth: Indexes and Execution Plans: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 18)
Notes: [1_Clustered-vs-NonClustered-Index](../../02_Database/1_Clustered-vs-NonClustered-Index.md), [2_Covering-Index-And-Included-Columns](../../02_Database/2_Covering-Index-And-Included-Columns.md), [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md), [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (statistics section)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and code to open for detail.

Honest scope: my repo has no SQL Server tuning demo with real execution plans. The answers below are the technically correct production approach, grounded in my concept notes. Where a number is version-specific I flag it with *verify*.

---

## 1. 🔥 A query that took 100 ms now takes 30 seconds in production. Walk me through your investigation.

**Say it:**
"First I ask what changed, because a 300x jump is rarely gradual. A deployment, a data growth spike, an index or statistics change, a new parameter value, or a blocking chain. Then I split the problem in two: is the query slow because it is running slowly, or because it is waiting? I check `sys.dm_exec_requests` and `wait_type`. If it is waiting on locks, that is blocking and I find the head blocker. If it is running, I get the actual execution plan, or better, look in Query Store, which keeps old and new plans side by side. A plan that changed from a seek to a scan, a key lookup repeated a million times, or a huge gap between estimated and actual rows tells me the cause. The usual suspects are parameter sniffing, stale statistics and a missing or dropped index. Mitigate first, for example force the last good plan in Query Store, then fix the root cause and add a guard so it does not come back."

**Why it's true:**
- Waiting vs running decides everything. Blocking is not fixed by an index.
- Query Store (SQL Server 2016+, per database, must be enabled) gives plan history, duration regressions and a one-click plan force. That is the fastest safe mitigation.
- Check the basics too: is the server short on memory, is tempdb spilling, did the data grow 10x, did compatibility level or cardinality estimator change after an upgrade.
- Fix with evidence: compare logical reads before and after, not only duration. Duration depends on cache and load, reads do not.

```sql
-- 1. Is it blocked or running?
SELECT r.session_id, r.status, r.wait_type, r.wait_time, r.blocking_session_id,
       r.logical_reads, t.text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50;

-- 2. See I/O cost of the suspect query
SET STATISTICS IO, TIME ON;
```

**Trap:** *"No Query Store, and you cannot reproduce it on your laptop."* → "I capture the actual plan on the live server for the slow parameter values, with `sys.dm_exec_query_stats` for the cached plan, and compare it with the plan from a fast parameter set. I never test with only the small dev dataset."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) (section 2, what to look for in the plan). Related: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) shows a projection read model, which keeps reads narrow.

---

## 2. Clustered vs non-clustered index: what does the choice of clustered key affect for every other index?

**Say it:**
"The clustered index is the table itself, sorted by the key, one per table. Every non-clustered index stores its own columns plus the clustered key as the pointer back to the row. So the clustered key is copied into every other index. A wide key, like a composite or a GUID, makes every index bigger, which means more pages, more memory and slower writes. That is why I want the clustered key narrow, unique, static and ever-increasing, for example a `BIGINT IDENTITY`. A random GUID as clustered key causes page splits and fragmentation because new rows land in the middle of full pages. If I need a GUID for the outside world, I keep a bigint clustered key internally and a unique index on the public GUID, or use a time-ordered GUID."

**Why it's true:**
- Non-clustered leaf row = index key columns + clustered key + included columns. A key lookup uses that clustered key to find the row.
- If the clustered key changes (not static), every non-clustered index entry must change too. So avoid updatable keys.
- Random GUID is 16 bytes vs 8 for bigint or 4 for int, and inserts scatter across the B-tree, so you get page splits and poor cache locality.
- Sequential options: `NEWSEQUENTIALID()` as a column default, or `Guid.CreateVersion7()` in .NET 9+. Trade-off: slightly predictable.
- PK and clustered index are different things. They only default together.

```sql
CREATE TABLE Orders (
    Id BIGINT IDENTITY PRIMARY KEY CLUSTERED,   -- narrow, increasing
    PublicId UNIQUEIDENTIFIER NOT NULL,          -- exposed to clients
    CustomerId INT NOT NULL
);
CREATE UNIQUE NONCLUSTERED INDEX IX_Orders_PublicId ON Orders(PublicId);
```

**Trap:** *"Is the clustered index always on the primary key?"* → "No. It is the default, but I can cluster on something else, for example a time column for a log table, while keeping the PK nonclustered."

**More:** [1_Clustered-vs-NonClustered-Index](../../02_Database/1_Clustered-vs-NonClustered-Index.md) (sections 3, 6, 7).

---

## 3. What is a key lookup and when is it a problem? How does a covering index remove it?

**Say it:**
"A key lookup happens when I seek a non-clustered index, but the query needs a column that is not in it. SQL Server then goes back to the clustered index once per matching row to fetch the missing columns. For 3 rows that is nothing. For 50,000 rows it is 50,000 random B-tree walks, roughly 150,000 page reads, and the optimizer may give up on the index and scan instead. The fix is a covering index: put the search columns in the key and the select-only columns in `INCLUDE`, so the index answers the query alone. I only do this for hot queries, because every included column adds size and write cost."

**Why it's true:**
- Cost is the number of trips, not the number of columns. Both missing columns come in the same trip.
- `INCLUDE` columns are stored only at the leaf, are not sorted, and do not count toward the key size limit. Key columns are stored at every level.
- `SELECT *` almost never gets covered, because you would copy the table.
- Do not include huge columns (`NVARCHAR(MAX)`). The index becomes almost as big as the table.
- A covering index is tied to the query. If the query adds a new column, coverage breaks silently and the lookup returns.

```sql
-- Hot query
SELECT Status, Total FROM Orders WHERE CustomerId = @c;

CREATE NONCLUSTERED INDEX IX_Orders_Customer
ON Orders(CustomerId)
INCLUDE (Status, Total);
```

In EF Core, a projection (`Select`) that only asks for those columns makes covering possible:

```csharp
db.Orders.Where(o => o.CustomerId == c)
         .Select(o => new { o.Status, o.Total });   // not the whole entity
```

**Trap:** *"Should I remove every key lookup you see?"* → "No. Few rows means cheap. I fix it only when the executions count is high on a hot query."

**More:** [2_Covering-Index-And-Included-Columns](../../02_Database/2_Covering-Index-And-Included-Columns.md). Projection in code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs).

---

## 4. Index seek vs scan: is a scan always bad?

**Say it:**
"No. A seek walks the B-tree to the matching range and reads only that. A scan reads the whole index or table. A scan is bad when the table is big and I need few rows, like `WHERE OrderId = 5` on 50 million rows. A scan is correct, and even the best plan, when the table is tiny, or when the predicate matches a large part of the table. For `Status = 'Paid'` where 60% of rows are Paid, using an index means millions of key lookups, so a scan is cheaper. The optimizer picks using statistics, so I judge a scan by how many rows come out versus how many it read."

**Why it's true:**
- A seek can still be expensive: a seek with a huge range, or a seek plus millions of lookups.
- Selectivity is per value, not per column. With skewed data `Failed` (0.2%) seeks, `Paid` (60%) scans.
- Sequential scan reads are cheaper per page than random lookups, so the break-even point is often a few percent of the table (rule of thumb, depends on row width, verify per case).
- Look at the operator properties: *Actual Rows Read* vs *Actual Rows* shows wasted work.

**Trap:** *"The optimizer chose a scan although an index exists. Do you force the index?"* → "Not first. I check the estimate and statistics. A forced index hint is brittle, it breaks when data changes."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) (sections 1 and 2, "When is a scan fine?").

---

## 5. What makes a predicate non-SARGable? Give 3 examples you have seen in real code.

**Say it:**
"SARGable means the engine can seek an index on it. It breaks when I wrap the indexed column in a function or do math on it, because the index stores the raw value, sorted. SQL Server then has to compute the expression for every row. Three I see all the time: `WHERE YEAR(CreatedAt) = 2025`, `WHERE LEFT(Name, 3) = 'Ali'`, and `WHERE Total * 2 > 100`. Others are a leading wildcard like `LIKE '%abc'`, and implicit conversions, for example comparing a `VARCHAR` column to an `NVARCHAR` parameter. The rule is: keep the column bare on one side and move the work to the other side."

**Why it's true:**
- Rewrite `YEAR(CreatedAt) = 2025` as a half-open range, which also handles `datetime` time parts correctly.
- Implicit conversion is the sneaky one. Data type precedence makes SQL Server convert the column, not the parameter, when the parameter has higher precedence. The plan shows a `CONVERT_IMPLICIT` warning. In EF Core it happens when a string property has no `IsUnicode(false)` but the column is `varchar`.
- `ISNULL(col, 0) = 0` and `col + 0` are also non-SARGable.
- Persisted computed column plus index is the fix when you really need a function.

```sql
-- bad
WHERE YEAR(CreatedAt) = 2025
-- good
WHERE CreatedAt >= '2025-01-01' AND CreatedAt < '2026-01-01'
```

```csharp
// EF Core: match the column type so no implicit conversion
modelBuilder.Entity<Customer>().Property(c => c.Code).HasColumnType("varchar(20)").IsUnicode(false);

// LINQ: this translates to a range, which seeks
var from = new DateTime(2025, 1, 1);
db.Orders.Where(o => o.CreatedAt >= from && o.CreatedAt < from.AddYears(1));
```

**Trap:** *"Is `LIKE 'Ali%'` SARGable?"* → "Yes, a trailing wildcard is a range seek. Only the leading wildcard is not."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) (section 3, SARGable).

---

## 6. 🔥 Parameter sniffing: what is it, how do you spot it, how do you fix it?

**Say it:**
"When a stored procedure or parameterised query runs the first time, SQL Server compiles a plan using the actual parameter values, it 'sniffs' them, and caches that plan for reuse. That is normally good. It becomes a problem when the data is skewed. If the first call used a rare customer, the plan is a seek plus lookups. The next call with the biggest customer, 2 million rows, reuses that plan and takes 30 seconds. The tell-tale sign is the same query is fast for some parameters and slow for others, and recompiling or clearing the plan makes it fast again. In the plan XML, the compiled value differs a lot from the runtime value. Fixes, from least to most invasive: update statistics, `OPTION (RECOMPILE)` for rarely run heavy queries, `OPTIMIZE FOR` a typical or `UNKNOWN` value, splitting into separate paths for small and big tenants, or forcing a good plan in Query Store. On newer versions the parameter sensitive plan feature may help."

**Why it's true:**
- Spot it: plan properties show `ParameterCompiledValue` and `ParameterRuntimeValue`. Query Store shows two or more plans for the same query with very different durations.
- `OPTION (RECOMPILE)` costs a compile per execution (CPU), fine for reports, bad for a 1,000 calls per second endpoint.
- `OPTIMIZE FOR UNKNOWN` uses average density, so the plan is mediocre for everyone, but predictable.
- Query Store forcing is a mitigation, it needs monitoring in case forcing fails after a schema change.
- SQL Server 2022 added Parameter Sensitive Plan optimization (compat level 160). Treat it as a helper, not a guarantee. *verify* behaviour on your build.
- Do not "fix" it by restarting the server or clearing the whole plan cache in production. That causes a compile storm.

```sql
-- Option A: recompile this one statement
SELECT ... FROM Orders WHERE CustomerId = @c OPTION (RECOMPILE);

-- Option B: plan for a typical value
SELECT ... FROM Orders WHERE CustomerId = @c OPTION (OPTIMIZE FOR (@c UNKNOWN));

-- Option C: force the known good plan
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 7;
```

```csharp
// EF Core: skewed tenant data, route the whale tenants to a different query shape
var q = isBigTenant ? BigTenantQuery(db, id) : NormalQuery(db, id);
```

**Trap:** *"Why not just use `OPTION (RECOMPILE)` everywhere?"* → "Compile CPU on a hot path, and plan cache churn. I use it where the query is heavy and rare."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) (skewed data section) and [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 1, statistics).

---

## 7. Stale statistics: symptoms and fix.

**Say it:**
"Statistics are the summary of how many rows each value has, and the optimizer trusts them to choose a plan. When data changes a lot and the stats do not, estimates go wrong. Symptoms: a query that was fine slowly gets worse, estimated rows are far from actual rows, a seek plan is used for millions of rows, or small memory grants and spills to tempdb. The classic case is a big nightly load, where new rows are above the highest value in the histogram, so the optimizer estimates one row. The fix is to update the statistics, with a full scan on important tables if the sample is not good enough, and to have a regular maintenance job. I also leave auto update statistics on, and consider async update for large tables."

**Why it's true:**
- Auto update triggers after a threshold of modifications. The older threshold was about 20% of rows plus 500, which is too slow for huge tables. Newer versions at compat level 130+ use a dynamic, lower threshold for big tables. *verify* the exact formula for your version.
- Sampling can miss skew. `UPDATE STATISTICS ... WITH FULLSCAN` is accurate but costs I/O.
- Updating statistics invalidates cached plans that depend on them, so plans recompile with the new numbers.
- Index rebuild updates that index's stats with a full scan. A reorganize does not. Do not rebuild only to refresh stats, update stats directly (cheaper).
- `AUTO_UPDATE_STATISTICS_ASYNC` avoids the query waiting for the stats update, but that first query uses the old stats.

```sql
UPDATE STATISTICS dbo.Orders WITH FULLSCAN;                 -- one table
EXEC sp_updatestats;                                        -- whole DB (blunt)
DBCC SHOW_STATISTICS ('dbo.Orders', 'IX_Orders_CustomerId'); -- inspect histogram
SELECT name, auto_created, STATS_DATE(object_id, stats_id) FROM sys.stats WHERE object_id = OBJECT_ID('dbo.Orders');
```

**Trap:** *"Stats are fresh but the estimate is still wrong. Why?"* → "Then it is not staleness. Correlated columns, skew beyond the histogram's 200 steps, table variables, or functions in the predicate. I look at those next."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 1), [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md).

---

## 8. You have 12 indexes on a write-heavy table. What is the cost and how do you decide which to drop?

**Say it:**
"Every insert and delete touches all 12 indexes plus the clustered one, and an update touches every index that contains a changed column. So I pay in write latency, log volume, lock footprint, storage, memory in the buffer pool, and maintenance time. To decide, I measure. I look at `sys.dm_db_index_usage_stats` for reads versus updates, and find indexes with many writes and almost no reads. I also look for duplicates and indexes whose key is a left-prefix of another index. Before dropping, I observe across a full business cycle, month-end included, because usage stats reset on a restart. Then I disable rather than drop first, so I can rebuild it quickly if some report breaks, and drop after a safe period."

**Why it's true:**
- Usage stats reset when the instance restarts (and in some versions on index rebuild, *verify*). One week of data can miss quarter-end jobs.
- Never drop an index that enforces a unique constraint or backs a foreign key without checking.
- Consolidate: `(A)` and `(A,B)` usually means keep `(A,B)`, unless `(A)` is much narrower and used for a hot count.
- Write-heavy tables benefit from fewer, wider (covering) indexes than many narrow ones, but wide indexes cost more per write. It is a balance.
- Query Store plus index usage tells you which queries depend on an index.

```sql
SELECT OBJECT_NAME(i.object_id) AS tbl, i.name,
       s.user_seeks, s.user_scans, s.user_lookups, s.user_updates
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s
  ON s.object_id = i.object_id AND s.index_id = i.index_id AND s.database_id = DB_ID()
WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
ORDER BY s.user_updates DESC;

ALTER INDEX IX_Orders_Old ON dbo.Orders DISABLE;   -- reversible, drop later
```

**Trap:** *"Why disable and not drop?"* → "Disable keeps the definition. If something breaks I rebuild it. A drop means I need the script, and a rebuild on a big table takes time."

**More:** [1_Clustered-vs-NonClustered-Index](../../02_Database/1_Clustered-vs-NonClustered-Index.md) (section 5, trade-offs), [2_Covering-Index-And-Included-Columns](../../02_Database/2_Covering-Index-And-Included-Columns.md) (section 6).

---

## 9. Composite index `(A, B, C)`: which queries use it and which do not?

**Say it:**
"A composite index is one sorted list: sorted by A, ties by B, ties by C, like a phone book. So it can seek when the query uses a leftmost prefix: A, or A and B, or A and B and C. A query on only B, or only C, or B and C cannot seek, because those values are scattered. A query on A and C can seek on A, and then filter C as a residual predicate. One more rule: after a range condition on a column, the later columns cannot be used for seeking. So `A = 1 AND B > 5 AND C = 3` seeks on A and B, then filters C. Put equality columns first, then the range or sort column. This also decides `ORDER BY`: the index can avoid a sort if the order matches."

**Why it's true:**
- SQL Server has no skip scan. A `WHERE B = 2` can still use the index as a full index scan if the index covers the query, but that is a scan, not a seek.
- Column order is a design decision: most selective is not always first. Equality first, then range, then order-by columns.
- `ORDER BY A, B` is satisfied. `ORDER BY A, C` needs a sort unless B is a constant equality.
- Seek predicate vs residual predicate shows in the plan operator properties.

```sql
CREATE INDEX IX_Orders_ABC ON Orders(CustomerId, Status, CreatedAt);

WHERE CustomerId = 1                                  -- seek
WHERE CustomerId = 1 AND Status = 'Paid'              -- seek
WHERE CustomerId = 1 AND CreatedAt > '2025-01-01'     -- seek on A, residual on C
WHERE Status = 'Paid'                                 -- no seek
```

**Trap:** *"Does the order of the WHERE conditions in my query matter?"* → "No. The optimizer reorders them. Only the order of the columns in the index matters."

**More:** [2_Covering-Index-And-Included-Columns](../../02_Database/2_Covering-Index-And-Included-Columns.md) (section 3, leftmost prefix).

---

## 10. How do you find missing and unused indexes in a live system?

**Say it:**
"For missing indexes I start with the missing-index DMVs and Query Store, but I treat them as hints, not orders. The DMV does not consider existing indexes well, may suggest near duplicates, and does not know write cost. I take the top suggestions by estimated impact, check the real query in Query Store, and design one index that serves several queries. For unused indexes I use `sys.dm_db_index_usage_stats`, looking at reads versus updates, over a long enough window. Then I validate in staging with the actual plan, and watch logical reads after release."

**Why it's true:**
- Missing index DMVs are reset on restart, are limited to a number of entries per DB, and do not suggest filtered, columnstore or good key ordering.
- Plans also carry `MissingIndexes` XML nodes, which is how SSMS shows the green hint.
- Unused: no seeks, scans or lookups but many updates. Also check `sys.dm_db_index_operational_stats` for lock and latch contention caused by an index.
- Azure SQL has Automatic Tuning that can create and drop indexes with automatic revert. Useful, but I still review.
- Always create with `ONLINE = ON` on Enterprise/Azure for big tables, and off-peak. *verify* edition support.

```sql
SELECT TOP 20
  d.statement AS tbl, d.equality_columns, d.inequality_columns, d.included_columns,
  s.user_seeks, s.avg_total_user_cost, s.avg_user_impact
FROM sys.dm_db_missing_index_group_stats s
JOIN sys.dm_db_missing_index_groups g ON g.index_group_handle = s.group_handle
JOIN sys.dm_db_missing_index_details d ON d.index_handle = g.index_handle
ORDER BY s.user_seeks * s.avg_total_user_cost * s.avg_user_impact DESC;
```

**Trap:** *"The DMV says 99% impact. Do you just create it?"* → "No. 99% of one query's cost, not of the system. I check how often it runs and the write cost on that table."

**More:** [2_Covering-Index-And-Included-Columns](../../02_Database/2_Covering-Index-And-Included-Columns.md), [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) ("Who decides what": SQL Server only suggests).

---

## 11. 🧠 Estimated vs actual rows in a plan are far apart. What does that tell you?

**Say it:**
"It tells me the optimizer made its choices on wrong information, so I cannot trust the shape of the plan. Everything after that operator is built on the bad number: join type, join order, parallelism, and the memory grant. Underestimate means the optimizer picked nested loops and a small grant, and then it runs millions of times or spills to tempdb. Overestimate means a huge memory grant, wasted memory and blocked queries waiting for grants. I look for the cause: stale statistics, parameter sniffing, skew, correlated columns, table variables or multi-statement table functions, scalar functions, or a non-SARGable predicate the optimizer could not estimate. Then I fix the cause, not the symptom."

**Why it's true:**
- Look at the first operator where estimate and actual diverge. Later ones are just inheriting the error.
- Table variables got fixed row estimates in older versions. Deferred compilation arrived in SQL Server 2019 (compat 150). Temp tables get real statistics.
- The legacy and new cardinality estimator (compat 70 vs 120+) assume column independence differently. A correlated pair like City and Zip is a classic miss.
- Also check "Actual Number of Executions". A nested loop inner side with estimate 1 and actual 500,000 executions is a red flag.
- Fixes: update stats with fullscan, multi-column statistics, rewrite the predicate, replace TVF with inline TVF, break a complex query into steps using a temp table.

**Trap:** *"Plan is slow but estimated equals actual. Now what?"* → "Then the estimates are fine and the plan is just expensive: look at I/O, missing index, or the sheer data volume. Maybe the query itself needs to change."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md), [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (statistics).

---

## 12. Filtered index, columnstore index: when would you reach for each?

**Say it:**
"A filtered index indexes only a subset of rows. I use it when the rows I query are rare compared with the table. Typical cases: unprocessed outbox rows `WHERE ProcessedAt IS NULL`, failed or pending jobs, or active rows when most rows are soft deleted. It is tiny and cheap to maintain. The limit is that the query's predicate must match the filter, and parameterised queries may not match it. Columnstore is for analytics: it stores data by column, compressed, and uses batch mode processing, so scans, aggregations and group-bys over millions of rows are much faster. I use it for reporting or fact tables, or a non-clustered columnstore for near real-time analytics on an OLTP table. I do not use it for single-row lookups and frequent small updates."

**Why it's true:**
- Filtered index with a parameter: `WHERE Status = @s` cannot use `WHERE Status = 'Failed'` index because the plan must be valid for any value. Use `OPTION (RECOMPILE)` or a literal.
- Filtered index needs some `SET` options (such as `QUOTED_IDENTIFIER`) to be on. A common cause of "cannot create / cannot use" errors.
- Columnstore compression is often many times smaller than rowstore. The exact ratio depends on data, *verify* on your data.
- Delta store plus background tuple mover handle trickle inserts. Heavy updates and deletes fragment rowgroups.
- Both are narrow tools. Columnstore on a hot OLTP table adds write overhead.

```sql
CREATE NONCLUSTERED INDEX IX_Outbox_Pending
ON Outbox(CreatedAt) INCLUDE (Id, Payload)
WHERE ProcessedAt IS NULL;
```

```csharp
// EF Core filtered index
modelBuilder.Entity<OutboxMessage>()
    .HasIndex(o => o.CreatedAt)
    .HasFilter("[ProcessedAt] IS NULL");
```

**Trap:** *"Why will my EF query not use the filtered index?"* → "EF sends parameters. If the filter needs a literal, the optimizer cannot prove the match. I write the predicate so it matches the filter text, like `ProcessedAt == null`, which EF emits as `IS NULL` and does match."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) (filtered index section, outbox example).

---

## 13. A `LIKE '%abc'` search is slow. Options?

**Say it:**
"A leading wildcard means the engine cannot seek, since the index is sorted from the first character. So it scans. First I ask if I really need contains-search. If the requirement is 'ends with', I can store a persisted computed column with the reversed string, index it, and search `LIKE 'cba%'`. If I need real word search, I use SQL Server Full-Text Search with `CONTAINS`. If I need contains on arbitrary substrings, fuzzy matching, ranking, typo tolerance, then I move search to a search engine like Elasticsearch or Azure AI Search, fed from the database through the outbox. For a small table, or an admin screen, an occasional scan is fine and I leave it."

**Why it's true:**
- Full-text indexes are word based. They do not do arbitrary substring matches like `%bc%` inside a word.
- Trigram or n-gram tables work, but you maintain them. A search engine does this better.
- A scan reads the whole index. A narrow covering index on just the search column makes that scan much cheaper than scanning the table.
- Collation matters. A case-insensitive collation scan is slower than a binary collation scan. Do not change collation just for this.
- Keep the search index eventually consistent: update it from events, not in the same request.

```sql
ALTER TABLE Customers ADD NameReversed AS REVERSE(Name) PERSISTED;
CREATE INDEX IX_Customers_NameReversed ON Customers(NameReversed);
-- WHERE NameReversed LIKE REVERSE('abc') + '%'
```

**Trap:** *"Can I add a leading-wildcard index hint to make it seek?"* → "No hint creates a seek on a pattern the B-tree cannot navigate. Only the structure of the data changes that."

**More:** [3_Selectivity-And-Execution-Plans](../../02_Database/3_Selectivity-And-Execution-Plans.md) (section 3), [17_Search](../../02_Database/17_Search.md).

---

### Quick recall
Investigate waiting vs running, then plan, Query Store, and what changed. Clustered key is copied into every index, so narrow and increasing. Key lookup is cheap for few rows, covering index with `INCLUDE` for hot queries. Scan is fine for small tables or when most rows are needed. Do not wrap the indexed column in a function. Parameter sniffing: same query, fast for some values, fix with stats, recompile, OPTIMIZE FOR, or force plan. Stale stats give bad estimates, update with fullscan where needed. Measure before dropping an index and disable first. `(A,B,C)` uses the leftmost prefix, equality columns first. Missing-index DMVs are hints only. Estimated vs actual gap means bad information, fix the first divergence. Filtered for rare rows, columnstore for analytics. `%abc` needs reversed column, full-text, or a search engine.

Next: Topic 19, Transactions, Isolation, Concurrency.
