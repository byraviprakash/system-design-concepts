# 2.6 Complete Request Flow (DNS, CDN, API, Cache & Database)

> **Module:** [02 – Web Infrastructure](README.md) · **Prev:** [Caching](05-caching.md) · **Next module:** [03 – APIs & Communication](../03-apis-and-communication/README.md)

## Simple idea

This topic **joins everything** from Module 01 and 02 into one picture. Example: you open a shopping app and see the home page with products.

## Diagram – full architecture

![Complete request flow](images/complete-request-flow.png)

<sub>Diagram source: [images/complete-request-flow.mmd](images/complete-request-flow.mmd)</sub>

## Steps in words

1. **DNS** gives the IP of `shop.com` and `cdn.shop.com`.
2. **CDN** returns logo, JS, CSS, product images from the nearest edge.
3. The app calls `GET https://api.shop.com/products?page=1`.
4. **WAF / DDoS protection** blocks bad traffic.
5. **Load balancer** terminates TLS and picks a healthy server.
6. **API gateway** checks the JWT, applies rate limits, routes to the product service.
7. **App server** checks **Redis**. Hit → return. Miss → query **DB** (reads from **read replica**), save to Redis.
8. Slow side work (emails, analytics events) is pushed to a **message queue** and done by workers later.
9. JSON response goes back the same way; the browser renders.

## Where each part is explained (+)

| Part | Topic |
|------|-------|
| DNS | [1.1 Open a website](../01-system-design-foundations/01-what-happens-when-you-open-a-website.md) |
| CDN | [2.2 CDN](02-cdn.md) |
| TLS | [2.4 SSL](04-ssl-certificates.md) |
| LB | [2.1 Load Balancer](01-load-balancer.md) |
| Cache | [2.5 Caching](05-caching.md) |
| Replica | [4.3 Replication vs Sharding](../04-databases-and-data-scaling/03-replication-vs-sharding.md) |
| Queue | [5.3 Message Queues](../05-distributed-systems/03-message-queues.md) |
| Rate limit | [5.5 Rate Limiting](../05-distributed-systems/05-rate-limiting.md) |

## ✏️ Correction / Be careful (+)

- Not every system needs **all** these boxes. A small app = one server + one DB. Add parts when a real problem appears (traffic, latency, availability).
- Reading from a **replica** can return slightly **old** data (replication lag). For "read your own write" (e.g. just updated profile) read from the primary.

## ❓ Scenario questions (practice) (+)

**Q1. The page is slow. How do you find which step is slow?**
<details><summary>Show answer</summary>

Use browser DevTools network timing (DNS, connect, TLS, TTFB), plus server-side **distributed tracing** (OpenTelemetry → Jaeger / App Insights) to see time in gateway, service, Redis and DB.
</details>

**Q2. Where would you put the "send order confirmation email" step and why?**
<details><summary>Show answer</summary>

In a message queue processed by a worker. The user should not wait for the email server; if email fails it can be retried.
</details>
