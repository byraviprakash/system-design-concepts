# 2.3 Forward Proxy vs Reverse Proxy

> **Module:** [02 – Web Infrastructure](README.md) · **Prev:** [CDN](02-cdn.md) · **Next:** [SSL Certificates](04-ssl-certificates.md)

## Simple idea

A **proxy** is a middle-man server between client and server.

- **Forward proxy** – works **for the clients**. Server sees the proxy, not the real client. ("Hides the client".)
- **Reverse proxy** – works **for the servers**. Client sees the proxy, not the real servers. ("Hides the server".)

## Diagram

![Forward vs reverse proxy](images/forward-vs-reverse-proxy.png)

<sub>Diagram source: [images/forward-vs-reverse-proxy.mmd](images/forward-vs-reverse-proxy.mmd)</sub>

## Comparison

| Point | Forward Proxy | Reverse Proxy |
|------|---------------|---------------|
| Sits near | Clients | Servers |
| Who configures it | Client side (company network, browser settings) | Server owner |
| Hides | Client IP | Server IPs / internal setup |
| Uses | Content filtering in office/school, bypass geo-blocks, caching for many users, anonymity, VPN-like | Load balancing, SSL termination, caching, compression, WAF/security, rate limiting, one domain for many services (API gateway) |
| Examples | Squid, corporate proxies | Nginx, HAProxy, Envoy, Traefik, YARP, Cloudflare |

## ✏️ Correction / Be careful (+)

- A **VPN is not the same** as a forward proxy. A VPN encrypts **all** traffic of the device at the network level; a proxy usually handles only certain apps/protocols (HTTP). Both can hide your IP.
- **Load balancer, API gateway, CDN** are all **kinds of reverse proxy** with extra features.
- Behind a reverse proxy, your app sees the proxy IP. Read the real client IP from `X-Forwarded-For`:

```csharp
// ASP.NET Core behind Nginx / LB
app.UseForwardedHeaders(new ForwardedHeadersOptions {
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```
Only trust these headers from **known proxies** (KnownProxies/KnownNetworks), or attackers can fake their IP.

## ❓ Scenario questions (practice) (+)

**Q1. A school wants to block social media for students. Which proxy?**
<details><summary>Show answer</summary>

Forward proxy – all student traffic goes through it, and it filters by domain.
</details>

**Q2. You have 5 microservices and want one public domain `api.shop.com` with paths `/orders`, `/users`. Which proxy?**
<details><summary>Show answer</summary>

Reverse proxy / API gateway routing by path to each service.
</details>

**Q3. Your logs show every request comes from IP 10.0.0.5. What is wrong?**
<details><summary>Show answer</summary>

That is the reverse proxy's IP. Configure forwarded headers middleware to read `X-Forwarded-For` from trusted proxies.
</details>
