# 02. Architecture & Data Trade-Offs (Monolith vs. Modulith vs. Microservices, SQL vs. NoSQL, Sync vs. Async)

> **Navigation**: [Comparisons Index](README.md) | [Previous: Java vs Go/Kotlin/Python](01_Java_vs_Go_Kotlin_Python.md)

---

### Q1. Monolith vs. Modular Monolith (Spring Modulith) vs. Microservices?
**Answer:**
- **Classic Monolith:** Easy start, fast joins/tx — turns into a "big ball of mud" if boundaries erode.
- **Modular Monolith (Spring Modulith):** **Best default for 80% of teams!** Single deployable unit with **enforced module boundaries + event decoupling** — extract a microservice *only* when team size or scaling demands it!
- **Microservices:** Independent scaling/deploys — pays a heavy tax (network latency, Saga/Outbox, distributed tracing, K8s ops).

> **💡 Simple Explanation:** Starting with microservices on day one is like buying 10 separate food trucks before proving one recipe sells — a Modular Monolith keeps one clean kitchen divided into strict stations until demand truly justifies expanding.
>
> **🌍 Real-World Use Case:** Amazon Prime Video and Shopify famously consolidated/kept modular monolith cores to slash infra bills and latency while reserving microservices for genuinely independent high-scale hotspots.

---

### Q2. SQL vs. NoSQL — Senior vs. Junior Answer?
**Answer:**
- **Junior Answer:** *"NoSQL is faster and scales better than SQL."* (Wrong / outdated!)
- **Senior Answer:** *"SQL (PostgreSQL) handles ACID transactions, complex joins, reporting, and millions of rows easily with B+Trees + replicas. Pick NoSQL (DynamoDB, Cassandra, MongoDB, Redis) only when access patterns are strictly fixed and demand horizontal write sharding, flexible documents, or sub-ms key-value speed."*

> **💡 Simple Explanation:** SQL is a well-organized spreadsheet that links tables together cleanly; NoSQL is a warehouse of pre-packed labeled boxes built for super-fast grab-and-go when you already know exactly what you're picking up.
>
> **🌍 Real-World Use Case:** Fintech apps keep account balances and ledger entries in PostgreSQL (strong ACID), while caching sessions in Redis and streaming massive IoT/click logs into Cassandra or ClickHouse.

---

### Q3. Synchronous (REST/gRPC) vs. Asynchronous (Kafka/SQS) — when to pick which?
**Answer:**
- **Synchronous:** When the caller **needs the answer immediately** to continue (login auth, balance check, price quote). Keep chains shallow (≤ 2–3 hops!) so availability doesn't multiply downward ($0.99^5 = 95\%$).
- **Asynchronous:** When work is slow, bursty, or decoupled (emails, invoices, analytics, search indexing, event fan-out).

> **💡 Simple Explanation:** Sync is calling a friend on the phone and holding until they answer; Async is sending a WhatsApp message and continuing your day while they reply when free.
>
> **🌍 Real-World Use Case:** On an Amazon checkout click, payment capture runs synchronously so you immediately see success, while warehouse picking, GST invoices, and confirmation emails run asynchronously over Kafka/SQS.
