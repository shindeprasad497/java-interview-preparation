# API Comparison Series — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **2 guides** in `api-comparison-series/`.

## 01. Java vs. Go vs. Kotlin vs. Python — Honest Backend Trade-Offs

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Java 25 (Virtual Threads) vs. Go (Goroutines) — which wins for high-concurrency backends?** | Go is a nimble scooter built to zip into tight cloud spaces instantly, while modern Java 25 is a turbo-charged luxury bus that takes a second longer to start but comfortably carries huge enterprise workloads with unmatched safety gear. | Cloud infrastructure tools (Kubernetes, Terraform, Prometheus) pick Go, while core banking, e-commerce, and enterprise ERP systems thrive on Java + Spring Boot. |
| **Q2. Java vs. Kotlin for Spring Boot — is switching worth it?** | Modern Java 25 + JSpecify has caught up to most everyday perks that made teams jump to Kotlin — switching now is mostly about team preference, not survival! | Teams already fluent in Kotlin love Spring Boot + Kotlin for concise backend APIs; large enterprise Java orgs stay on Java 21/25 LTS to maximize hiring speed and library support. |
| **Q3. Java (Spring AI) vs. Python for AI & Agentic Backends?** | Python is the science lab where new medicines are invented; Java + Spring AI is the industrial hospital system that safely delivers them to millions of patients 24/7. | AI startups train/evaluate models in Python, while banks and SaaS companies run customer-facing RAG gateways and `@McpTool` enterprise agents directly inside Spring Boot. |

## 02. Architecture & Data Trade-Offs (Monolith vs. Modulith vs. Microservices, SQL vs. NoSQL, Sync vs. Async)

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Monolith vs. Modular Monolith (Spring Modulith) vs. Microservices?** | Starting with microservices on day one is like buying 10 separate food trucks before proving one recipe sells — a Modular Monolith keeps one clean kitchen divided into strict stations until demand truly justifies expanding. | Amazon Prime Video and Shopify famously consolidated/kept modular monolith cores to slash infra bills and latency while reserving microservices for genuinely independent high-scale hotspots. |
| **Q2. SQL vs. NoSQL — Senior vs. Junior Answer?** | SQL is a well-organized spreadsheet that links tables together cleanly; NoSQL is a warehouse of pre-packed labeled boxes built for super-fast grab-and-go when you already know exactly what you're picking up. | Fintech apps keep account balances and ledger entries in PostgreSQL (strong ACID), while caching sessions in Redis and streaming massive IoT/click logs into Cassandra or ClickHouse. |
| **Q3. Synchronous (REST/gRPC) vs. Asynchronous (Kafka/SQS) — when to pick which?** | Sync is calling a friend on the phone and holding until they answer; Async is sending a WhatsApp message and continuing your day while they reply when free. | On an Amazon checkout click, payment capture runs synchronously so you immediately see success, while warehouse picking, GST invoices, and confirmation emails run asynchronously over Kafka/SQS. |
