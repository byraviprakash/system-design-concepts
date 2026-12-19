# 4.6 Key-Value Database

> **Module:** [04 – Databases & Data Scaling](README.md) · **Prev:** [Document DB](05-document-database.md) · **Next:** [Column-Family DB](07-column-family-database.md)

## Simple idea

The simplest database: like a giant **dictionary / hash map**. You store a **value** under a unique **key** and get it back by that key in **O(1)** time.

Examples: **Redis, Memcached, Amazon DynamoDB, etcd, Riak, Azure Cache for Redis**.

## Diagram

![Key value store](images/key-value-store.png)

<sub>Diagram source: [images/key-value-store.mmd](images/key-value-store.mmd)</sub>

## Features

- Very **fast** (Redis keeps data in RAM: sub-millisecond).
- Simple API: `GET`, `SET`, `DELETE`, `EXPIRE` (TTL).
- Easy to scale horizontally (keys are hashed to nodes).
- Redis also has rich types: strings, lists, sets, **sorted sets** (leaderboards), hashes, streams, pub/sub.

## Use cases

- **Caching** DB results.
- **Session store**.
- **Shopping cart**.
- **Rate limiting counters**.
- **Leaderboards** (sorted set).
- **Distributed locks** (with care).
- Feature flags / config (etcd, Consul).

## .NET example – StackExchange.Redis (+)

```csharp
var redis = await ConnectionMultiplexer.ConnectAsync("localhost:6379");
var db = redis.GetDatabase();
await db.StringSetAsync("session:abc123", "{\"userId\":7}", TimeSpan.FromMinutes(30));
string? s = await db.StringGetAsync("session:abc123");

// leaderboard
await db.SortedSetIncrementAsync("leaderboard", "ravi", 50);
var top10 = await db.SortedSetRangeByRankWithScoresAsync("leaderboard", 0, 9, Order.Descending);
```

## Limits (+)

- You can only query **by key** (no "find all users in Patna" unless you build your own index).
- Value is usually opaque to the DB.
- RAM-based stores are costly per GB; persistence options (RDB/AOF in Redis) matter if data must survive restarts.

## ✏️ Correction / Be careful (+)

- **DynamoDB** is often called key-value, but it is really **key-value + document** (items with attributes, secondary indexes, partition key + sort key).
- Redis is **not only a cache**; but if you use it as the main DB, turn on persistence and replication, and understand failover can lose the last writes.

## ❓ Scenario questions (practice) (+)

**Q1. You need a real-time top-100 gaming leaderboard for 10M players. Which DB and structure?**
<details><summary>Show answer</summary>

Redis **sorted set**: `ZINCRBY` to update score, `ZREVRANGE 0 99` to read top 100 – both O(log N).
</details>
