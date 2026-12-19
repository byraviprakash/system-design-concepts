# 5.4 Write Through vs Write Back (Cache Write Strategies)

> **Module:** [05 – Distributed Systems](README.md) · **Prev:** [Message Queues](03-message-queues.md) · **Next:** [Rate Limiting](05-rate-limiting.md)

## Simple idea

When data is **written**, how do we update the **cache** and the **database**?

- **Write-through** – write to cache **and** DB **at the same time** (synchronously). Then reply.
- **Write-back (write-behind)** – write to **cache only**, reply fast; cache writes to DB **later** (async, in batches).
- **Write-around** – write to **DB only**; cache is filled later on a read miss.

## Diagram

![Write through vs write back](images/write-through-vs-write-back.png)

<sub>Diagram source: [images/write-through-vs-write-back.mmd](images/write-through-vs-write-back.mmd)</sub>

## Comparison

| Point | Write-through | Write-back | Write-around |
|------|---------------|-----------|--------------|
| Write speed | Slower (2 writes) | **Fastest** | Normal |
| Data safety | **Safe** | Risk of **data loss** if cache dies before flush | Safe |
| Cache freshness | Always fresh | Always fresh (cache is newest) | Stale until read/invalidate |
| Read after write | Hit | Hit | Miss |
| Good for | Read-heavy data that must be correct (profiles, product info) | Write-heavy, loss-tolerant (counters, likes, views, metrics) | Write-once-rarely-read (logs, archives) |

## ✏️ Correction / Be careful (+)

- Write-through can still leave cache and DB **inconsistent** if one write fails – handle failures (retry, or delete cache key).
- Write-back needs a **durable** cache (Redis with AOF + replication) if you can't lose data, and still has risk. Don't use it for money.
- In practice many apps use **cache-aside + invalidate on write** (update DB, then delete cache key) – simpler than true write-through. Covered in [2.5 Caching](../02-web-infrastructure/05-caching.md).

## .NET sketch – write-back for view counts (+)

```csharp
// on each view: fast increment in Redis
await redis.StringIncrementAsync($"views:{postId}");

// background job every 30s: flush to SQL in a batch
public class FlushViews(IConnectionMultiplexer mux, AppDb db) : BackgroundService {
    protected override async Task ExecuteAsync(CancellationToken ct) {
        while (!ct.IsCancellationRequested) {
            // read & reset counters, then UPDATE posts SET views = views + @n ...
            await Task.Delay(TimeSpan.FromSeconds(30), ct);
        }
    }
}
```

## ❓ Scenario questions (practice) (+)

**Q1. YouTube view counter with millions of views per minute. Which strategy?**
<details><summary>Show answer</summary>

Write-back: increment in cache, flush to DB in batches. Losing a few views in a crash is acceptable.
</details>

**Q2. Bank account balance cache. Which?**
<details><summary>Show answer</summary>

Write-through (or no cache for balance / read from DB) – correctness first, never lose a write.
</details>
