# 02. AWS Databases, IAM, VPC & Secrets Manager

> **Navigation**: [AWS Cloud Index](README.md) | [Previous: Compute, Storage & Messaging](01_Compute_Storage_and_Messaging.md)

---

### Q1. RDS vs. Aurora vs. DynamoDB — how do you choose?
**Answer:**
- **RDS (PostgreSQL/MySQL):** Standard managed relational DB (automated backups, Multi-AZ failover).
- **Aurora:** Cloud-native storage engine separating compute from storage (6 copies across 3 AZs, fast read replicas, sub-minute failover).
- **DynamoDB:** Serverless key-value / wide-column NoSQL with **single-digit ms latency at massive scale** — requires **query-driven single-table design** (no arbitrary SQL JOINs!).

> **💡 Simple Explanation:** RDS is a classic rented restaurant kitchen, Aurora is a high-tech kitchen with automatic backup stoves across three buildings, and DynamoDB is an ultra-fast vending machine built only for pre-packed exact orders.
>
> **🌍 Real-World Use Case:** Banking ledgers and complex reporting live on Aurora PostgreSQL, while Amazon shopping carts, gaming leaderboards, and high-RPS session stores run on DynamoDB.

---

### Q2. IAM Least Privilege, VPC Subnets & Secrets Manager?
**Answer:**
- **IAM Roles (Zero Long-Lived Keys!):** Assign IAM roles directly to ECS/EKS pods (`IRSA` / Pod Identity) — never hardcode `AWS_ACCESS_KEY_ID` inside apps or `.env` files!
- **VPC Design:** Put **ALB / NAT Gateway** in **Public Subnets**; put **Spring Boot pods & RDS/Redis** strictly inside **Private Subnets** (no direct internet IP!).
- **Secrets Manager / Parameter Store:** Inject DB passwords & API keys at runtime with **automatic rotation** (unlike plain unencrypted GitHub/env files).

> **💡 Simple Explanation:** Think of a VPC like a bank building — customers wait in the public lobby (Load Balancer), tellers and the vault stay locked behind keycard doors (Private Subnets), and staff wear temporary expiring badges (IAM Roles) instead of carrying master keys forever.
>
> **🌍 Real-World Use Case:** SOC2/PCI-DSS compliant fintech apps on AWS enforce private-subnet databases, automatic 30-day RDS credential rotation via Secrets Manager, and zero static IAM access keys.
