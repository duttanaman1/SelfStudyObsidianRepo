# Why this matters

Retries are **necessary** but also **dangerous**.
Used wrong, they turn small failures into **retry storms** and cascading outages.

> _Most large outages are caused by retries without discipline._

---

# 1️⃣ Timeouts (always start here)

## What is a timeout?

**Definition:** The maximum time a caller waits before treating an operation as failed.

**Why timeouts come first**

- Without timeouts → no retries
- Prevent thread exhaustion
- Detect slow (gray) failures

## How to choose timeouts

- Based on **p99 latency**, not averages
- Different timeouts per hop
- Downstream timeout < upstream timeout

**Interview line**

> “Timeouts define failure; retries only react to it.”

---

# 2️⃣ Retry Strategy

## When retries are safe

✅ Network glitches
✅ Transient timeouts
❌ Validation errors
❌ Non-idempotent writes (without safeguards)

---

## Retry count

- Keep it small (2–3)
- Unlimited retries = outage multiplier

---

## Retry conditions

Retry only on:

- 5xx errors
- Timeouts
- Connection failures

Do **not** retry on:

- 4xx
- Business-rule failures

---

# 3️⃣ Backoff Strategies (this is critical)

## ❌ Immediate retry (anti-pattern)

- All clients retry at once
- Causes retry storm

---

## ✅ Exponential Backoff

**Definition:** Increase wait time exponentially after each failure.

Example:

`100ms → 200ms → 400ms → 800ms`

---

## ✅ Exponential Backoff + Jitter (best practice)

**Why jitter**

- De-correlates retries
- Prevents synchronized spikes

**Common jitter types**

- Full jitter
- Equal jitter
- Decorrelated jitter

**Interview line**

> “Exponential backoff without jitter still causes synchronized failure.”

---

# 4️⃣ Retry Pattern (design-level view)

## Basic Retry Pattern

1. Call service
2. If transient failure:
    
    - Wait (backoff)
    - Retry
3. If retries exhausted:
    - Fail fast
    - Escalate
---

## Retry + Timeout + Backoff (minimum safe combo)

- Timeout defines failure
- Retry handles transient errors
- Backoff protects the system

---

## Retry + Circuit Breaker (production-grade)

- Retry when circuit is closed
- Stop retrying when open
- Resume after cool-down

---

## Retry + Idempotency (critical for writes)

- Use [[Idempotency|idempotency]] keys
- Safe retries without duplicates

---

# 5️⃣ Where retries belong (important insight 💡)

## Client-side retries (preferred)

- Caller understands context
- Prevents cascading retries

## Server-side retries (dangerous)

- Multiplies retries invisibly
- Hard to control

> Retrying in both client and server is a common outage cause.

---

# 6️⃣ Read vs Write retries

## Reads

- Usually safe
- Aggressive retries OK (within limits)

## Writes

- Risky
- Require [[Idempotency]] or deduplication

---

# 7️⃣ Retry Budget (advanced but impressive)

**Definition:** Limit total retries as a percentage of traffic.

Example:

- Retry budget = 5%
- Once exceeded → fail fast

**Why**

- Protects system during sustained failure

---

# 8️⃣ Real-world examples

|System|Strategy|
|---|---|
|HTTP APIs|Client retries + backoff|
|Kafka producers|Retries + idempotence|
|DB calls|Small retries + timeout|
|Payment systems|Idempotent writes + bounded retries|

---

# Common anti-patterns 🚨

- Retrying without timeout
- Retrying non-idempotent writes
- Infinite retries
- Retrying on 4xx errors
- No jitter
