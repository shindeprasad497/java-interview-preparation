# Cloud AWS — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **2 guides** in `cloud-aws/`.

## 01. AWS Compute, Storage & Messaging (ECS/EKS/Lambda, S3, SQS/SNS)

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. ECS vs. EKS vs. AWS Lambda — when should Java teams pick each?** | Lambda is ordering a cab per trip, ECS Fargate is leasing a serviced apartment (zero maintenance), and EKS is owning an entire apartment building (full control, full janitor work!). | Mid-size SaaS companies run core Spring Boot APIs on ECS Fargate for stability and low ops cost, while offloading PDF/image thumbnail triggers to Lambda + S3. |
| **Q2. Amazon S3 Patterns — Presigned URLs & Lifecycle Policies?** | Instead of carrying your friend's heavy suitcase through your living room, a presigned URL hands them a one-time locker key directly at the storage warehouse. | Apps like Slack, Notion, and Instagram/YouTube upload engines use presigned URLs to keep API servers lightweight and avoid JVM heap/bandwidth exhaustion. |
| **Q3. SQS vs. SNS vs. Apache Kafka — how do they differ?** | SNS is a megaphone announcing to everyone, SQS is a single-ticket inbox where each worker grabs one job, and Kafka is a permanent security video tape that multiple teams can rewind and replay anytime. | E-commerce order events fan out via **SNS → multiple SQS queues** (Inventory, Billing, Email) for low-ops decoupling, while real-time fraud/analytics pipelines stream millions of events/sec through **Kafka (MSK)**. |

## 02. AWS Databases, IAM, VPC & Secrets Manager

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. RDS vs. Aurora vs. DynamoDB — how do you choose?** | RDS is a classic rented restaurant kitchen, Aurora is a high-tech kitchen with automatic backup stoves across three buildings, and DynamoDB is an ultra-fast vending machine built only for pre-packed exact orders. | Banking ledgers and complex reporting live on Aurora PostgreSQL, while Amazon shopping carts, gaming leaderboards, and high-RPS session stores run on DynamoDB. |
| **Q2. IAM Least Privilege, VPC Subnets & Secrets Manager?** | Think of a VPC like a bank building — customers wait in the public lobby (Load Balancer), tellers and the vault stay locked behind keycard doors (Private Subnets), and staff wear temporary expiring badges (IAM Roles) instead of carrying master keys forever. | SOC2/PCI-DSS compliant fintech apps on AWS enforce private-subnet databases, automatic 30-day RDS credential rotation via Secrets Manager, and zero static IAM access keys. |
