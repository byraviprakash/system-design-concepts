# System Design – Complete Notes

## How these notes are organised

```
system-design-complete-notes/
├── README.md                ← you are here (index)
├── 01-system-design-foundations/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 02-web-infrastructure/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 03-apis-and-communication/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 04-databases-and-data-scaling/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 05-distributed-systems/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 06-architecture-and-design-principles/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 07-security-and-authentication/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
├── 08-real-world-system-design/
│   ├── README.md            ← module index
│   ├── 01-....md            ← one file per topic
│   └── images/              ← diagrams (.png) + Mermaid source (.mmd)
```

Every topic file has: **simple notes**, **diagrams as images**, tables, and where useful **C# / .NET code**.

## Legend

| Mark | Meaning |
|------|---------|
| (+) | Extra / deeper content: code examples, advanced concepts and interview tips. |
| ✏️ **Correction / Be careful** | Places where common explanations (and often tutorials) are wrong, outdated or incomplete, with the correct version. |
| ❓ **Scenario questions** | Interview-style practice. Answers are hidden – click **Show answer**. |

## Roadmap

![Course roadmap](images/course-roadmap.png)

<sub>Diagram source: [images/course-roadmap.mmd](images/course-roadmap.mmd)</sub>

## Table of contents

| Module / Topic |
|----------------|
| **[Module 01 – System Design Foundations](01-system-design-foundations/README.md)** |
| &nbsp;&nbsp;[1.1 What Happens When You Open a Website / Mobile App?](01-system-design-foundations/01-what-happens-when-you-open-a-website.md) |
| &nbsp;&nbsp;[1.2 HLD vs LLD (High-Level Design vs Low-Level Design)](01-system-design-foundations/02-hld-vs-lld.md) |
| &nbsp;&nbsp;[1.3 Horizontal vs Vertical Scaling](01-system-design-foundations/03-horizontal-vs-vertical-scaling.md) |
| **[Module 02 – Web Infrastructure](02-web-infrastructure/README.md)** |
| &nbsp;&nbsp;[2.1 Load Balancer](02-web-infrastructure/01-load-balancer.md) |
| &nbsp;&nbsp;[2.2 Content Delivery Network (CDN)](02-web-infrastructure/02-cdn.md) |
| &nbsp;&nbsp;[2.3 Forward Proxy vs Reverse Proxy](02-web-infrastructure/03-forward-vs-reverse-proxy.md) |
| &nbsp;&nbsp;[2.4 SSL / TLS Certificates](02-web-infrastructure/04-ssl-certificates.md) |
| &nbsp;&nbsp;[2.5 Caching](02-web-infrastructure/05-caching.md) |
| &nbsp;&nbsp;[2.6 Complete Request Flow (DNS, CDN, API, Cache & Database)](02-web-infrastructure/06-complete-request-flow.md) |
| **[Module 03 – APIs & Communication](03-apis-and-communication/README.md)** |
| &nbsp;&nbsp;[3.1 What are APIs?](03-apis-and-communication/01-what-are-apis.md) |
| &nbsp;&nbsp;[3.2 REST, SOAP, GraphQL, gRPC & WebSockets](03-apis-and-communication/02-rest-soap-graphql-grpc-websockets.md) |
| &nbsp;&nbsp;[3.3 API vs SDK](03-apis-and-communication/03-api-vs-sdk.md) |
| **[Module 04 – Databases & Data Scaling](04-databases-and-data-scaling/README.md)** |
| &nbsp;&nbsp;[4.1 Database Partitioning](04-databases-and-data-scaling/01-database-partitioning.md) |
| &nbsp;&nbsp;[4.2 Partitioning vs Sharding](04-databases-and-data-scaling/02-partitioning-vs-sharding.md) |
| &nbsp;&nbsp;[4.3 Replication vs Sharding](04-databases-and-data-scaling/03-replication-vs-sharding.md) |
| &nbsp;&nbsp;[4.4 SQL vs NoSQL](04-databases-and-data-scaling/04-sql-vs-nosql.md) |
| &nbsp;&nbsp;[4.5 Document Database](04-databases-and-data-scaling/05-document-database.md) |
| &nbsp;&nbsp;[4.6 Key-Value Database](04-databases-and-data-scaling/06-key-value-database.md) |
| &nbsp;&nbsp;[4.7 Column-Family (Wide-Column) Database](04-databases-and-data-scaling/07-column-family-database.md) |
| &nbsp;&nbsp;[4.8 Graph Database](04-databases-and-data-scaling/08-graph-database.md) |
| **[Module 05 – Distributed Systems](05-distributed-systems/README.md)** |
| &nbsp;&nbsp;[5.1 CAP Theorem](05-distributed-systems/01-cap-theorem.md) |
| &nbsp;&nbsp;[5.2 ACID vs BASE](05-distributed-systems/02-acid-vs-base.md) |
| &nbsp;&nbsp;[5.3 Message Queues](05-distributed-systems/03-message-queues.md) |
| &nbsp;&nbsp;[5.4 Write Through vs Write Back (Cache Write Strategies)](05-distributed-systems/04-write-through-vs-write-back.md) |
| &nbsp;&nbsp;[5.5 Rate Limiting](05-distributed-systems/05-rate-limiting.md) |
| **[Module 06 – Architecture & Design Principles](06-architecture-and-design-principles/README.md)** |
| &nbsp;&nbsp;[6.1 Microservices Architecture](06-architecture-and-design-principles/01-microservices-architecture.md) |
| &nbsp;&nbsp;[6.2 SOLID Principles](06-architecture-and-design-principles/02-solid-principles.md) |
| **[Module 07 – Security & Authentication](07-security-and-authentication/README.md)** |
| &nbsp;&nbsp;[7.1 Security Layers in System Design](07-security-and-authentication/01-security-layers.md) |
| &nbsp;&nbsp;[7.2 JWT (JSON Web Token)](07-security-and-authentication/02-jwt.md) |
| &nbsp;&nbsp;[7.3 Session vs JWT](07-security-and-authentication/03-session-vs-jwt.md) |
| **[Module 08 – Real-World System Design](08-real-world-system-design/README.md)** |
| &nbsp;&nbsp;[8.1 Instagram System Design](08-real-world-system-design/01-instagram-system-design.md) |
| &nbsp;&nbsp;[8.2 IRCTC Tatkal Booking System Design](08-real-world-system-design/02-irctc-tatkal-booking.md) |
| &nbsp;&nbsp;[8.3 UPI System Design](08-real-world-system-design/03-upi-system-design.md) |

## How to view the diagrams

- Open this folder in **VS Code** (Markdown preview: `Ctrl+Shift+V`), **Obsidian**, **Typora**, or push it to **GitHub** – the `.png` images show directly.
- To change a diagram, edit its `.mmd` file and re-render with `npx -p @mermaid-js/mermaid-cli mmdc -i x.mmd -o x.png -s 2 -b white`, or paste it into [mermaid.live](https://mermaid.live).
