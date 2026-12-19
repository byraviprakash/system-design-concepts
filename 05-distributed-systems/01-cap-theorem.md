# 5.1 CAP Theorem

> **Module:** [05 – Distributed Systems](README.md) · **Next:** [ACID vs BASE](02-acid-vs-base.md)

## Simple idea

In a **distributed** data system (data on many nodes), you want three things:

- **C – Consistency:** every read gets the **latest write** (all nodes show the same data).
- **A – Availability:** every request to a working node gets a **response** (not an error), even if not the latest.
- **P – Partition tolerance:** the system keeps working even if the **network between nodes breaks**.

**CAP theorem (Eric Brewer):** when a **network partition happens**, you must choose **C or A**. You can't have both at that moment.

## Diagram – CAP triangle

![Cap triangle](images/cap-triangle.png)

<sub>Diagram source: [images/cap-triangle.mmd](images/cap-triangle.mmd)</sub>

## Diagram – what happens during a partition

![Cap partition choice](images/cap-partition-choice.png)

<sub>Diagram source: [images/cap-partition-choice.mmd](images/cap-partition-choice.mmd)</sub>

## Real examples

- **Bank balance / stock count / ticket seat** → prefer **CP** (better to fail than show wrong data).
- **Social media likes, view counts, product reviews, DNS** → prefer **AP** (show something, fix later = eventual consistency).

## PACELC (better version) (+)

**If Partition → choose A or C; Else (normal time) → choose Latency or Consistency.**
Even with no network failure, strong consistency costs latency (waiting for replicas). E.g. DynamoDB/Cassandra = PA/EL; Spanner = PC/EC.

## ✏️ Correction / Be careful (+)

- **"Pick any 2 of 3" is a common mistake.** In a real distributed system network partitions **will** happen, so **P is not optional**. The real choice is **C vs A during a partition**. "CA" only describes a single-node system.
- "Consistency" in CAP = **linearizability**, which is **different** from the "C" in **ACID** (which means data obeys rules/constraints).
- Many databases are **tunable** (Cassandra QUORUM, Cosmos DB 5 consistency levels, MongoDB read/write concerns) – it's not a fixed label.

## ❓ Scenario questions (practice) (+)

**Q1. IRCTC seat booking across 2 data centers; the link between them breaks. CP or AP?**
<details><summary>Show answer</summary>

CP – reject or delay bookings rather than sell the same seat twice.
</details>

**Q2. Instagram like count during a partition?**
<details><summary>Show answer</summary>

AP – show a slightly old like count; it will catch up later.
</details>
