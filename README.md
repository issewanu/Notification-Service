# Technical Specification: Multi-Channel Notification System

## Overview

When a client initiates a notification, a POST request hits our notification service with an idempotency key. First thing we do is check our idempotency store — if the key exists, we return the stored response immediately. If it's new, we persist the notification record with status `pending` and push it into the priority queue.

This system supports push, SMS, and email delivery for 1M+ users. It guarantees no duplicate sends, no missed sends, and graceful degradation when third-party providers fail.

---

## 1. Ingestion

Client sends `POST /notify` with:

```json
{
  "idempotency_key": "uuid-generated-by-caller",
  "user_id": "usr_123",
  "notification_type": "otp | transaction | promotion",
  "channel": "push | sms | email",
  "data": {}
}
```

On receipt, we check the idempotency store. Key exists → return stored response immediately. Key is new → persist a notification record with status `pending` and push to the priority queue.

---

## 2. Priority Queue

The priority queue has three tiers:

| Tier | Examples |
|------|----------|
| High | OTPs, security alerts |
| Medium | Transaction receipts, order updates |
| Low | Promotions, marketing |

This ensures a bulk promotional send never delays an OTP. Workers pull from each tier independently.

---

## 3. Pre-Dispatch Checks

Every message passes through three checks before dispatch:

**Rate limiter (Redis)**
Tracks a counter keyed by `user_id + channel + notification_type` with a TTL matching the allowed time window. Exceed the threshold → message is dropped. This prevents duplicate bursts caused by upstream bugs.

**User preference service**
Resolves contact details (phone number, email, device token) and checks opt-in status per channel. If the user opted out of SMS, the message is dropped here regardless of priority.

**Templating service**
Formats the raw payload for its target channel — correct structure, country codes on phone numbers, signatures, and so on.

---

## 4. Channel Queues

After templating, messages are routed into channel-specific queues — one for push, one for SMS, one for email. Each queue has its own workers.

This is the primary graceful degradation mechanism. If the SMS provider goes down and the SMS queue backs up, the push and email queues keep processing completely unaffected. Adding a new channel (e.g. WhatsApp) is just a new queue and worker — no changes to the core system.

---

## 5. Dispatch and Reliability

**Idempotency guard**
Before every dispatch attempt, the worker checks the notification tracker. If status is already `sent`, it skips. This prevents retries from causing duplicate sends.

**Retry policy**
On provider failure, the worker retries with exponential backoff (e.g. 5s → 15s → 45s), up to 5 attempts. Once retries are exhausted, the message moves to a dead letter queue for review.

**Provider fallback**
Each channel maintains at least two provider integrations. If Provider A is consistently failing, the worker falls back to Provider B automatically.

---

## 6. Delivery Confirmation

Providers like Twilio and SendGrid fire webhook callbacks on delivery. Our service listens for these and updates the notification tracker: `pending` → `sent` → `delivered` or `failed`. This means tracking reflects actual delivery, not just dispatch attempt.

---

## 7. Notification Tracker

Every dispatch attempt and status update is logged. This serves as the audit trail and is what the idempotency check at dispatch reads from.

Statuses: `pending` → `sent` → `delivered` / `failed`

Written by: ingestion (pending), dispatch worker (sent), provider webhook (delivered/failed)  
Read by: dispatch worker (idempotency check)

---

## 8. User Communication

For any notification with an uncertain outcome — like a provider timeout — the user sees `pending`, not `failed`. Once the webhook resolves it or the retry succeeds, they are notified of the final status.

---

## Architecture Diagram

![Notification System Flow](https://i.imgur.com/placeholder.png)

*(See attached diagram)*
