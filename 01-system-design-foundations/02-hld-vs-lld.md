# 1.2 HLD vs LLD (High-Level Design vs Low-Level Design)

> **Module:** [01 – System Design Foundations](README.md) · **Prev:** [Open a website](01-what-happens-when-you-open-a-website.md) · **Next:** [Scaling](03-horizontal-vs-vertical-scaling.md)

## Simple idea

- **HLD** = the **big picture**. Which boxes (services, DB, cache, queue, LB, CDN) exist and how they talk.
- **LLD** = the **inside of one box**. Classes, interfaces, methods, DB tables, design patterns.

Think of building a house: HLD is the map of rooms; LLD is the wiring and plumbing inside each room.

## Comparison

| Point | HLD | LLD |
|------|-----|-----|
| Focus | Whole system architecture | One module / service in detail |
| Made by | Architect / senior engineer | Developers |
| Contains | Services, DBs, caches, queues, APIs, data flow, scaling plan | Class diagrams, interfaces, method signatures, DB schema, patterns |
| Questions it answers | SQL or NoSQL? How many servers? Where to cache? | Which classes? Which pattern? How to handle this edge case? |
| Interview example | "Design Instagram" | "Design a parking lot", "Design Splitwise classes" |
| Output | Architecture diagram | UML class / sequence diagrams, code skeleton |

## Diagram – HLD view vs LLD view

![Hld vs lld](images/hld-vs-lld.png)

<sub>Diagram source: [images/hld-vs-lld.mmd](images/hld-vs-lld.mmd)</sub>

## .NET example – LLD level code (+)

```csharp
public interface IOrderRepository { Task<Order?> GetAsync(Guid id); Task AddAsync(Order o); }
public interface IPaymentGateway  { Task<bool> ChargeAsync(Guid orderId, decimal amount); }

public class OrderService(IOrderRepository repo, IPaymentGateway pay)
{
    public async Task<Order> PlaceAsync(Guid userId, decimal amount)
    {
        var order = new Order(Guid.NewGuid(), userId, amount, "PENDING");
        await repo.AddAsync(order);
        order = order with { Status = await pay.ChargeAsync(order.Id, amount) ? "PAID" : "FAILED" };
        return order;
    }
}
public record Order(Guid Id, Guid UserId, decimal Amount, string Status);
```
This is LLD: interfaces, classes, dependency injection. HLD would only say "Order Service talks to Payment Service and Orders DB".

## ✏️ Correction / Be careful (+)

- HLD and LLD are **not** done by totally different teams in every company. In practice they overlap; HLD first, then LLD.
- In interviews, **"system design" usually means HLD**. "Machine coding" / "object-oriented design" rounds mean LLD.
- A good HLD also lists **non-functional requirements** (latency, availability, scale numbers). Many people forget this.

## ❓ Scenario questions (practice) (+)

**Q1. The interviewer says "Design WhatsApp". Should you start with classes?**
<details><summary>Show answer</summary>

No. Start with requirements (functional + non-functional), rough numbers (users, messages/day), then HLD boxes (gateway, chat service, WebSocket servers, message store, queue). Go to LLD only if asked.
</details>

**Q2. You are told to "design a parking lot system". Which one is this?**
<details><summary>Show answer</summary>

LLD. They want classes like `ParkingLot`, `Floor`, `Spot`, `Ticket`, `Vehicle`, payment strategy, and how they interact.
</details>
