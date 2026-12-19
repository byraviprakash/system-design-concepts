# 4.1 Database Partitioning

> **Module:** [04 – Databases & Data Scaling](README.md) · **Next:** [Partitioning vs Sharding](02-partitioning-vs-sharding.md)

## Simple idea

When a table becomes very big (hundreds of millions of rows), queries and maintenance get slow. **Partitioning** = splitting one big table into **smaller pieces (partitions)**, while the app still sees it as one table (in the same DB server, usually).

## Two main kinds

### Horizontal partitioning (split by **rows**)

Same columns, different rows in each partition. E.g. orders of 2024 in one partition, 2025 in another.

### Vertical partitioning (split by **columns**)

Rarely-used or large columns go to a separate table. E.g. `users` (id, name, email) and `user_profile_blob` (id, photo, bio).

![Horizontal vs vertical partitioning](images/horizontal-vs-vertical-partitioning.png)

<sub>Diagram source: [images/horizontal-vs-vertical-partitioning.mmd](images/horizontal-vs-vertical-partitioning.mmd)</sub>

## Partitioning strategies (horizontal)

| Strategy | Rule | Example | Watch out |
|---------|------|---------|-----------|
| **Range** | Value ranges | date by month/year, id 1–1M | Hot partition (all new writes go to latest) |
| **List** | Fixed list of values | region IN ('IN','US') | Uneven sizes |
| **Hash** | `hash(key) % N` | user_id | Even spread; range queries hit all partitions |
| **Composite** | Mix | Range by date, then hash by user | More complex |

## Benefits

- **Partition pruning**: query `WHERE date >= '2026-01-01'` only scans the 2026 partition.
- Faster maintenance: drop old data by dropping a partition (no huge `DELETE`).
- Indexes are smaller per partition.

## SQL example (PostgreSQL) (+)

```sql
CREATE TABLE orders (id bigint, user_id bigint, amount numeric, created_at date)
  PARTITION BY RANGE (created_at);
CREATE TABLE orders_2025 PARTITION OF orders FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_2026 PARTITION OF orders FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
-- SQL Server: use PARTITION FUNCTION + PARTITION SCHEME
```

## ✏️ Correction / Be careful (+)

- Partitioning **does not** add more servers by itself. It helps query speed and management on **one DB**. To spread across servers you need **sharding** (next topic).
- Choose the **partition key** from how you query most often. A wrong key means every query scans every partition.
- Many small partitions (thousands) can make planning slower.

## ❓ Scenario questions (practice) (+)

**Q1. A logs table has 2 billion rows; you must delete logs older than 90 days every night and it locks the DB. Fix?**
<details><summary>Show answer</summary>

Range-partition by day (or week). Each night **drop** the oldest partition instead of running DELETE – instant and no heavy locking.
</details>

**Q2. Users table has a 5 MB `profile_photo` column and list pages are slow. Fix?**
<details><summary>Show answer</summary>

Vertical partitioning: move the photo to a separate table, or better, to object storage (S3/Blob) and keep only the URL.
</details>
