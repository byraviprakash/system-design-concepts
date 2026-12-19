# 8.3 UPI System Design

> **Module:** [08 – Real-World System Design](README.md) · **Prev:** [IRCTC Tatkal](02-irctc-tatkal-booking.md) · **Back to:** [Main index](../README.md)

## What is UPI?

**Unified Payments Interface** – India's real-time payment system run by **NPCI** (National Payments Corporation of India). You send money with a **VPA / UPI ID** (`ravi@okbank`) from apps like PhonePe, Google Pay, Paytm, BHIM. Money moves **bank account to bank account**, 24×7, in seconds.

## Main actors

- **Payer** & **Payee** (users / merchants).
- **PSP app (Payment Service Provider)** – PhonePe, GPay… (the app is the front end; it is not a bank account).
- **PSP bank / Payer bank / Payee bank** (remitter & beneficiary banks).
- **NPCI UPI switch** – central router: resolves VPAs, routes requests, does settlement.

## High-level flow (pay / push payment)

![Upi payment flow](images/upi-payment-flow.png)

<sub>Diagram source: [images/upi-payment-flow.mmd](images/upi-payment-flow.mmd)</sub>

## Architecture view

![Upi architecture](images/upi-architecture.png)

<sub>Diagram source: [images/upi-architecture.mmd](images/upi-architecture.mmd)</sub>

## Design challenges and solutions

| Challenge | Solution idea |
|-----------|---------------|
| **Huge scale** (well over 10 billion transactions per month, festival peaks) | Horizontally scaled stateless switches, partitioning by transaction ID, multi-data-center active-active |
| **Exactly-once money movement** | Unique transaction ID (idempotency), state machine per txn (INITIATED → DEBITED → CREDITED → SUCCESS / REVERSED), never duplicate a debit |
| **Debit success, credit fails / timeout** | **Auto-reversal** of the debit; status-check APIs; reconciliation with UTR (Saga-like compensation) |
| **Security** | UPI PIN encrypted on device (never seen by app), device binding to SIM/mobile number, 2FA (device + PIN), TLS + message signing, fraud scoring |
| **Bank downtime** | Timeouts, retries with same txn ID, "pending" state, later status check, health-based routing |
| **Audit & compliance** | Append-only ledger, full audit trails, data localization in India |

## Transaction state machine (+)

![Upi transaction states](images/upi-transaction-states.png)

<sub>Diagram source: [images/upi-transaction-states.mmd](images/upi-transaction-states.mmd)</sub>

## ✏️ Correction / Be careful (+)

- **PhonePe / GPay are not banks** and don't hold your UPI money (except wallet features). They are third-party app providers working through partner PSP banks.
- **Instant for the user ≠ instant settlement between banks.** The debit/credit to customer accounts is real-time; **interbank settlement** happens in batches (net settlement) through RBI.
- Exact NPCI internals are not public; this is a conceptual design based on public UPI specs.

## ❓ Scenario questions (practice) (+)

**Q1. User's money got debited but the merchant didn't receive it. What should happen?**
<details><summary>Show answer</summary>

Transaction is in a pending/deemed state. The switch does status checks; if credit is confirmed failed, the remitter bank **auto-reverses** the debit (within the TAT set by NPCI/RBI). Idempotent txn IDs ensure no double credit/debit.
</details>

**Q2. The app retries the payment request after a network timeout. How do you avoid charging twice?**
<details><summary>Show answer</summary>

Use the same transaction ID; the switch/bank treats it as idempotent and returns the original result instead of debiting again.
</details>
