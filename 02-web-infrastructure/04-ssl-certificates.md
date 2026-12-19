# 2.4 SSL / TLS Certificates

> **Module:** [02 – Web Infrastructure](README.md) · **Prev:** [Proxies](03-forward-vs-reverse-proxy.md) · **Next:** [Caching](05-caching.md)

## Simple idea

HTTP sends data as plain text; anyone in the middle (Wi-Fi, ISP) can read or change it. **HTTPS = HTTP + TLS**. TLS gives:

1. **Encryption** – nobody in the middle can read it.
2. **Integrity** – nobody can change it without being noticed.
3. **Authentication** – you are really talking to `bank.com`, proven by its **certificate**.

## What is a certificate?

A digital file that says "this **public key** belongs to **bank.com**", **signed by a Certificate Authority (CA)** that browsers trust (Let's Encrypt, DigiCert, GlobalSign…).

Contains: domain name, public key, issuer (CA), validity dates, signature.

**Chain of trust:** Root CA (built into OS/browser) → Intermediate CA → your site certificate.

## Diagram – TLS 1.3 handshake (simplified)

![Tls handshake](images/tls-handshake.png)

<sub>Diagram source: [images/tls-handshake.mmd](images/tls-handshake.mmd)</sub>

## Diagram – Chain of trust

![Certificate chain of trust](images/certificate-chain-of-trust.png)

<sub>Diagram source: [images/certificate-chain-of-trust.mmd](images/certificate-chain-of-trust.mmd)</sub>

## Asymmetric + symmetric

- **Asymmetric** (public/private key, RSA/ECDSA/ECDHE) – slow, used **only in the handshake** for identity and key agreement.
- **Symmetric** (AES-GCM / ChaCha20) – fast, used for the **actual data**.

## Types of certificates

- **DV** (Domain Validated) – proves you control the domain. Free from Let's Encrypt. Most sites.
- **OV / EV** – company is also checked. EV no longer shows a green bar in browsers.
- **Wildcard** – `*.example.com`. **SAN / multi-domain** – many names in one cert.

## SSL termination

Usually the **load balancer / reverse proxy** decrypts TLS (terminates), then sends plain HTTP (or re-encrypted HTTPS) to app servers. Saves CPU on app servers and you manage certificates in one place.

```csharp
// ASP.NET Core
app.UseHsts();               // tell browsers: always use HTTPS for this site
app.UseHttpsRedirection();   // http:// -> https://
```

## ✏️ Correction / Be careful (+)

- The name **"SSL" is old**. SSL 2.0/3.0 are broken and disabled. Today we use **TLS 1.2 and TLS 1.3**. People still say "SSL certificate" out of habit.
- The certificate does **not encrypt data by itself**. It proves identity and carries the public key; data is encrypted with a **session key** made during the handshake.
- In TLS 1.3, the client does **not** encrypt a "pre-master secret" with the server's RSA key anymore (that was old RSA key exchange in TLS 1.2). It uses **(EC)DHE**, which gives **forward secrecy**.
- HTTPS hides the path and body, but the **domain name** can still be seen (SNI, DNS) unless ECH/DoH are used.
- Certificates expire (Let's Encrypt: 90 days). Automate renewal (certbot, cloud-managed certs).

## ❓ Scenario questions (practice) (+)

**Q1. Your site suddenly shows "Your connection is not private" for all users on Monday morning. Most likely cause?**
<details><summary>Show answer</summary>

The certificate **expired** (auto-renew failed) or the server is not sending the intermediate certificate. Automate renewal and add expiry monitoring alerts.
</details>

**Q2. Why not use RSA for all data instead of AES?**
<details><summary>Show answer</summary>

Asymmetric crypto is hundreds of times slower. It is used only to agree on a key; then fast symmetric encryption handles the data.
</details>
