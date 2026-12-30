# 🧬 EF Core Notes — Index

> Cleaned-up version of my OneNote `EF Core.one`. One topic per file, each ends with **🧠 Quick recall**.

| # | Topic | In one line |
|---|-------|-------------|
| 01 | [EF Core Basics](01-EF-Core-Basics.md) | DbContext, DbSet, EntityEntry, query pipeline |
| 02 | [Change Tracking & SaveChanges](02-Change-Tracking-and-SaveChanges.md) | States, DetectChanges, AsNoTracking, Update vs tracked |
| 03 | [Loading Related Data](03-Loading-Related-Data.md) | Include/ThenInclude, AsSplitQuery, lazy, explicit |
| 04 | [Relationships](04-Relationships-and-Related-Data.md) | 1:1, 1:M, M:M, parent-child insert, cascade delete |
| 05 | [Raw SQL, SPs & Views](05-Raw-SQL-Stored-Procs-and-Views.md) | FromSql*, ExecuteSql*, safe vs unsafe |
| 06 | [Mapping & Inheritance](06-Mapping-Conversions-and-Inheritance.md) | Value conversions, shadow props, TPH/TPT/TPC |
| 07 | [Transactions & Interceptors](07-Transactions-and-Interceptors.md) | BeginTransaction, events, interceptors |
| 08 | [Performance](08-Performance-Optimization.md) | IQueryable, AsNoTracking, Select, paging |
| 09 | [New Features & Multi-tenancy](09-New-EF-Features-and-MultiTenancy.md) | ExecuteUpdate, LeftJoin, query filters, sharding |

Related: [SQL notes](../SQL/README.md) · [Repository debate](../DotNet/23-Repository-Pattern-Debate.md) · [.NET notes](../DotNet/README.md)
