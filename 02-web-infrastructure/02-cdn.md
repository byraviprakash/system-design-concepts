# 2.2 Content Delivery Network (CDN)

> **Module:** [02 – Web Infrastructure](README.md) · **Prev:** [Load Balancer](01-load-balancer.md) · **Next:** [Forward vs Reverse Proxy](03-forward-vs-reverse-proxy.md)

## Simple idea

A **CDN** is a network of servers spread across the world (**edge servers / PoPs – Points of Presence**). They keep **copies of your static content** (images, videos, JS, CSS) close to users. A user in Delhi gets files from a Mumbai edge, not from a server in the USA.

## Benefits

- **Lower latency** – shorter distance.
- **Less load on origin** – most requests never reach your server.
- **Handles traffic spikes** and helps against **DDoS**.
- Lower bandwidth cost from origin.

## Diagram – CDN

![Cdn edge servers](images/cdn-edge-servers.png)

<sub>Diagram source: [images/cdn-edge-servers.mmd](images/cdn-edge-servers.mmd)</sub>

## Pull CDN vs Push CDN

| | **Pull CDN** | **Push CDN** |
|-|--------------|--------------|
| How | Edge fetches from origin on the **first request** (cache miss), then caches | You **upload** content to CDN in advance |
| Effort | Easy, automatic | You manage uploads |
| First user | Slower (miss) | Fast |
| Good for | Websites with lots of changing content | Big files that rarely change (videos, game downloads) |

## Diagram – Pull CDN flow

![Pull cdn flow](images/pull-cdn-flow.png)

<sub>Diagram source: [images/pull-cdn-flow.mmd](images/pull-cdn-flow.mmd)</sub>

## Cache control and invalidation

- Origin tells CDN how long to keep a file with headers: `Cache-Control: public, max-age=86400`.
- To change a file: **purge/invalidate** on the CDN, or better, use **versioned file names** (`app.3f9a1c.js`) so a new file = new URL.

```csharp
// ASP.NET Core: long cache for static files with hashed names
app.UseStaticFiles(new StaticFileOptions {
    OnPrepareResponse = ctx =>
        ctx.Context.Response.Headers.CacheControl = "public,max-age=31536000,immutable"
});
```

Examples: Cloudflare, Akamai, AWS CloudFront, Azure Front Door/CDN, Fastly.

## ✏️ Correction / Be careful (+)

- CDN is **not only for static files** any more. Modern CDNs also do edge compute (Cloudflare Workers), WAF, TLS termination, and can cache some API responses.
- Never cache **personal data** (user profile, cart) publicly on a CDN. Use `Cache-Control: private` or `no-store`.
- CDN does not replace a backend cache (Redis). They solve different problems.

## ❓ Scenario questions (practice) (+)

**Q1. You deployed a new CSS file but users still see the old design. Why and fix?**
<details><summary>Show answer</summary>

The CDN (and browser) still caches the old file until max-age ends. Fix: purge the CDN cache, and long term use hashed file names so every release has new URLs.
</details>

**Q2. A 4 GB game update is released at 10 AM to millions of players. Pull or push?**
<details><summary>Show answer</summary>

**Push** (pre-warm) the file to all edges before 10 AM; otherwise the first requests at every edge all hit the origin at once (thundering herd).
</details>
