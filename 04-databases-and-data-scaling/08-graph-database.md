# 4.8 Graph Database

> **Module:** [04 – Databases & Data Scaling](README.md) · **Prev:** [Column-Family DB](07-column-family-database.md) · **Next module:** [05 – Distributed Systems](../05-distributed-systems/README.md)

## Simple idea

Stores data as **nodes** (things: people, products) and **edges / relationships** (FOLLOWS, BOUGHT, FRIEND_OF), both with **properties**. Built to answer "how are these things connected?" very fast.

Examples: **Neo4j, Amazon Neptune, Azure Cosmos DB (Gremlin API), ArangoDB, TigerGraph**.

## Diagram – social graph

![Graph social network](images/graph-social-network.png)

<sub>Diagram source: [images/graph-social-network.mmd](images/graph-social-network.mmd)</sub>

## Why not SQL?

In SQL, "friends of friends of friends" = many self-JOINs on a big table – gets very slow with depth. A graph DB stores direct pointers between nodes (**index-free adjacency**), so following a relationship is cheap regardless of total data size.

## Query example (Cypher – Neo4j) (+)

```cypher
// Friends-of-friends of Ravi who are not already his friends
MATCH (me:Person {name:'Ravi'})-[:FRIEND_OF]->(f)-[:FRIEND_OF]->(fof)
WHERE NOT (me)-[:FRIEND_OF]->(fof) AND fof <> me
RETURN fof.name, count(*) AS mutualFriends
ORDER BY mutualFriends DESC LIMIT 10;
```

## Use cases

- Social networks (friend suggestions, "people you may know").
- **Recommendation engines** ("people who bought X also bought Y").
- **Fraud detection** (rings of accounts sharing phone/card/device).
- Knowledge graphs, network/IT topology, route finding.

## Limits (+)

- Not great for simple bulk aggregations or huge write-heavy logs.
- Sharding a graph is hard (edges cross shards).

## ✏️ Correction / Be careful (+)

- Graph DB does not mean "only for social media". The main question is: **are relationships the core of your queries?**
- For small relationship needs, SQL with recursive CTEs is often enough – don't add a new DB too early.

## ❓ Scenario questions (practice) (+)

**Q1. A bank wants to find groups of accounts that share the same device, phone and address to detect fraud rings. Which DB?**
<details><summary>Show answer</summary>

Graph DB – accounts, devices, phones, addresses as nodes; shared links as edges; run community/connected-component queries.
</details>
