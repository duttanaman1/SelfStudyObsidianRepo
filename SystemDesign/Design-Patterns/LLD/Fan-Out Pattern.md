The **fan-out pattern** is a design pattern used in distributed systems and messaging architectures where **one input (event/message/request) is split and sent to multiple consumers or services in parallel**.

# Simple idea

Instead of one component doing all the work, it:
➡️ **“fans out”** the task to multiple independent workers
➡️ each worker processes its part
➡️ results may be combined later (optional)

---

# 🔧 How it works

1. A producer sends a message/event
2. That message is duplicated or routed to multiple consumers
3. Each consumer processes it independently

---

# 📦 Example

Imagine an **e-commerce order placed**:

**Fan-out:**

- Inventory service → update stock
- Payment service → process payment
- Email service → send confirmation
- Analytics service → track purchase

All triggered from **one event**.

---

# 🧠 Where it's used

- Event-driven systems (Kafka, RabbitMQ, SNS/SQS)
- Microservices architectures
- Serverless workflows (AWS Lambda fan-out)
- Data pipelines

---

# 📊 Common implementations

## 1. Message broker (pub/sub)

- Topic receives one message
- Multiple subscribers receive copies

## 2. API gateway fan-out

- One request → multiple backend services

## 3. Parallel processing

- Split workload across workers (e.g., map-reduce style)

---

# ✅ Benefits

- Parallelism → faster processing
- Decoupling → services don’t depend on each other
- Scalability → add more consumers easily

---

# ⚠️ Challenges

- Harder debugging (distributed flow)
- Data consistency issues
- Handling failures across multiple consumers
- Need for idempotency (duplicate-safe processing)

---

# 🔁 Related pattern

- **Fan-in pattern** → combines results from multiple services back into one response
