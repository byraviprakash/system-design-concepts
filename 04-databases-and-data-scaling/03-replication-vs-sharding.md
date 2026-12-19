# 4.3 Replication vs Sharding

> **Module:** [04 – Databases & Data Scaling](README.md) · **Prev:** [Partitioning vs Sharding](02-partitioning-vs-sharding.md) · **Next:** [SQL vs NoSQL](04-sql-vs-nosql.md)

## Simple idea

- **Replication** = keep **copies of the same data** on many servers. → More **read** capacity + **high availability**.
- **Sharding** = **split** data so each server has **different** data. → More **write** capacity + **storage**.

## Diagram – replication

![Replication primary replica](images/replication-primary-replica.png)

<sub>Diagram source: [images/replication-primary-replica.mmd](images/replication-primary-replica.mmd)</sub>

## Diagram – sharding + replication together (real world)

![Sharding plus replication](images/sharding-plus-replication.png)

<sub>Diagram source: [images/sharding-plus-replication.mmd](images/sharding-plus-replication.mmd)</sub>

## Replication types

| Type | How | + / − |
|------|-----|-------|
| **Primary–replica (master–slave)** | One node takes writes, replicas copy | Simple; write limit = one node |
| **Multi-primary (master–master)** | Many nodes accept writes | Write conflicts must be solved |
| **Leaderless** | Write to many nodes, quorum (W + R > N) | Cassandra, DynamoDB; tunable consistency |
| **Synchronous** | Primary waits for replica to confirm | No data loss, slower writes |
| **Asynchronous** | Primary doesn't wait | Fast, but **replication lag** and possible loss on crash |

## Comparison

| Point | Replication | Sharding |
|------|-------------|----------|
| Data on each node | Same (copy) | Different (subset) |
| Helps | Reads, availability, backups, failover | Writes, storage size |
| Problem | Replication lag, stale reads | Cross-shard queries, resharding |
| Use together? | **Yes** – each shard is usually replicated |

## .NET example – read/write split (+)

```csharp
// two connection strings: Primary for writes, Replica for reads
builder.Services.AddDbContext<WriteDb>(o => o.UseSqlServer(cfg["ConnectionStrings:Primary"]));
builder.Services.AddDbContext<ReadDb>(o  => o.UseSqlServer(cfg["ConnectionStrings:Replica"])
                                            .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
```
(Azure SQL: `ApplicationIntent=ReadOnly` in the connection string sends reads to a readable secondary.)

## ✏️ Correction / Be careful (+)

- **Replication is not a backup.** If someone runs `DELETE FROM users`, it is replicated to every copy. Keep real backups / point-in-time restore.
- Use **"primary/replica"** or **"leader/follower"** words; "master/slave" is the old term.
- With async replication, a user may update the profile and then not see the change (read from a lagging replica). Fix: **read-your-writes** – read from primary for a few seconds after a write, or for that user's own data.

## ❓ Scenario questions (practice) (+)

**Q1. 95% of your traffic is reads, DB CPU is high. Replication or sharding?**
<details><summary>Show answer</summary>

Replication (add read replicas) + caching. Writes are small, so sharding is not needed yet.
</details>

**Q2. Your write traffic is too much for one primary and the data is 20 TB. What now?**
<details><summary>Show answer</summary>

Sharding (split writes and storage), with each shard replicated for availability.
</details>
