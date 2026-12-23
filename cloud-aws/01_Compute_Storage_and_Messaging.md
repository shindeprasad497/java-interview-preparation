# 01. AWS Compute, Storage & Messaging (ECS/EKS/Lambda, S3, SQS/SNS)

> **Navigation**: [AWS Cloud Index](README.md) | [Master Index](../README.md) | [Next: Databases, IAM & VPC](02_Databases_IAM_VPC_and_Secrets.md)

---

### Q1. ECS vs. EKS vs. AWS Lambda — when should Java teams pick each?
**Answer:**

| Service | Ops Overhead | Best For | Java Tip |
| :--- | :--- | :--- | :--- |
| **AWS Lambda** | Lowest (serverless) | Event-driven spikes, cron, webhooks | Watch cold start (use **SnapStart** or GraalVM Native!) |
| **ECS (Fargate)** | Low | Most Spring Boot microservices (no K8s tax!) | Simple scaling + native IAM task roles |
| **EKS (Kubernetes)** | High | Multi-cloud, complex meshes, huge fleets | Use IRSA / Pod Identity + Karpenter autoscaling |

> **💡 Simple Explanation:** Lambda is ordering a cab per trip, ECS Fargate is leasing a serviced apartment (zero maintenance), and EKS is owning an entire apartment building (full control, full janitor work!).
>
> **🌍 Real-World Use Case:** Mid-size SaaS companies run core Spring Boot APIs on ECS Fargate for stability and low ops cost, while offloading PDF/image thumbnail triggers to Lambda + S3.

---

### Q2. Amazon S3 Patterns — Presigned URLs & Lifecycle Policies?
**Answer:**
- **Presigned URLs:** Backend verifies auth and returns a short-lived signed S3 upload/download URL — files stream **directly between browser/mobile and S3** without passing 100 MB PDFs/videos through your Spring Boot pods!
- **Lifecycle Policies:** Auto-tier cold logs/backups from `S3 Standard` → `Intelligent-Tiering` → `Glacier Deep Archive` (cutting storage bills up to 90%).

> **💡 Simple Explanation:** Instead of carrying your friend's heavy suitcase through your living room, a presigned URL hands them a one-time locker key directly at the storage warehouse.
>
> **🌍 Real-World Use Case:** Apps like Slack, Notion, and Instagram/YouTube upload engines use presigned URLs to keep API servers lightweight and avoid JVM heap/bandwidth exhaustion.

---

### Q3. SQS vs. SNS vs. Apache Kafka — how do they differ?
**Answer:**
- **SNS (Pub/Sub fan-out):** Pushes a message to *multiple* subscribers simultaneously (SQS queues, Lambda, HTTP, Email).
- **SQS (Point-to-point Queue):** Managed durable queue with visibility timeout + DLQ; supports **Standard** (at-least-once, high throughput) and **FIFO** (ordered, deduplicated).
- **Kafka (MSK):** Replayable **append-only event log** with retention, high-throughput streaming, and multiple independent consumer groups!

> **💡 Simple Explanation:** SNS is a megaphone announcing to everyone, SQS is a single-ticket inbox where each worker grabs one job, and Kafka is a permanent security video tape that multiple teams can rewind and replay anytime.
>
> **🌍 Real-World Use Case:** E-commerce order events fan out via **SNS → multiple SQS queues** (Inventory, Billing, Email) for low-ops decoupling, while real-time fraud/analytics pipelines stream millions of events/sec through **Kafka (MSK)**.
