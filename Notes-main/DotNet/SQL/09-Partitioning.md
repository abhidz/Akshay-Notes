# 🧱 Table Partitioning in SQL Server

> **One line:** Divide a **large table/index** into smaller, manageable **partitions** by a key column (Date, ID). To the user it's **still one logical table**; SQL Server **physically stores partitions separately**.

---

## 🚀 How it improves performance
| Benefit | Explanation |
|---------|-------------|
| **Partition elimination** | Query on `SaleYear = 2022` only touches that partition → faster |
| **Maintenance** | Rebuild/reorganize indexes on **one partition**, not the whole table → less downtime |
| **Manageability** | Archive/switch old partitions quickly |
| **Reporting** | Helps range-based queries (e.g. by date), analytics |

## 🛠️ Setup — 3 steps

```sql
-- Step 1: Partition FUNCTION — defines the ranges
CREATE PARTITION FUNCTION pfSales (INT)
AS RANGE LEFT FOR VALUES (2021, 2022, 2023);

-- Step 2: Partition SCHEME — maps partitions to storage (filegroups)
CREATE PARTITION SCHEME psSales
AS PARTITION pfSales ALL TO ([PRIMARY]);

-- Step 3: Create the table ON the scheme, using the partition key
CREATE TABLE Sales (
    SaleID   INT,
    SaleYear INT,
    Amount   DECIMAL(18,2),
    CONSTRAINT PK_Sales PRIMARY KEY (SaleID, SaleYear)   -- partition key must be part of the key
) ON psSales(SaleYear);
```

> Only **one logical table** exists, but data is physically spread across partitions based on **SaleYear**.

## Other "split the data" ideas
- **Sharding** — split a DB across servers (by range or tenant) → see [EF Core multi-tenancy](../EFCore/09-New-EF-Features-and-MultiTenancy.md).
- **Partitioning** — within one database; **sharding** — across databases.

---

## 🧠 Quick recall
- Function (ranges) → Scheme (storage) → Table ON scheme.
- Partition key must be in the clustered/PK.
- Benefit = partition elimination + easier maintenance.
