# Design Patterns — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **2 guides** in design-patterns/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. SOLID Principles & Gang of Four (GoF) Design Patterns](01_SOLID_Principles_Design_Patterns.md)
- [02. Engineering Leadership, ADRs & Monolith Modernization](02_Engineering_Leadership_ADRs_Clean_Code.md)

---

## 01. SOLID Principles & Gang of Four (GoF) Design Patterns

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **1. Single Responsibility Principle (SRP)** | Think of it like a restaurant team where the chef cooks, the waiter serves, and the cashier handles bills. If one person tries to do everything, mistakes happen and fixing things becomes messy. | In a Zomato backend order flow, separate classes handle payment processing, database updates, and push notifications independently. |
| **2. Open/Closed Principle (OCP)** | Imagine a wall power socket that is closed to tinkering inside, but open to plugging in any new appliance like a lamp or charger through a standard adapter. | An e-commerce checkout system supports new payment methods like Apple Pay or Google Pay just by adding a new strategy class without editing core checkout code. |
| **3. Liskov Substitution Principle (LSP)** | If you buy a toy robot advertised to walk, substituting it with an advanced model should still let it walk without suddenly breaking or throwing an unexpected error. | A banking application processes standard withdrawals seamlessly whether the customer uses a savings account or a checking account behind the interface. |
| **4. Interface Segregation Principle (ISP)** | Instead of giving a universal remote control with buttons for every gadget in the house, you give users small remotes that only control the specific device they need. | A food delivery app worker profile separates delivery drivers from customer support agents so they only implement methods relevant to their daily tasks. |
| **5. Dependency Inversion Principle (DIP)** | Think of a lamp plugging into a wall socket instead of having its wires permanently soldered into the power plant; you can easily switch power companies anytime. | A notification service in a Spring Boot application plugs in either SendGrid or Twilio dynamically via an interface without changing the core business logic. |

## 02. Engineering Leadership, ADRs & Monolith Modernization

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Why are ADRs essential in senior software engineering?** | An ADR is like a diary entry left by the previous architects in a restaurant kitchen, explaining exactly why they chose a specific oven brand and why they rejected the other options. It stops the team from endlessly arguing over the same kitchen setup every time a new chef joins. | When a new backend engineer joins a Zomato engineering squad, they read the ADRs to instantly understand why the team uses Kafka instead of RabbitMQ for order delivery updates. |
| **Q2. What are the key breaking changes when migrating legacy Spring Boot apps to Spring Boot 3 & Java 21?** | Migrating to Spring Boot 3 is like renovating an old house where the city forces you to change every single pipe label from the old plumbing code to a completely new brand name. If you use any old custom tools that peek behind the walls illegally, the new strict building inspector will shut you down. | When upgrading a large banking application from Spring Boot 2 to 3, developers must change hundreds of import statements from javax.persistence to jakarta.persistence across all database entities. |
| **Q3. How do you conduct a Blameless Root Cause Analysis (RCA)?** | A blameless RCA is like a team of transit detectives investigating a train delay by looking at broken tracks and confusing signal lights instead of blaming the driver. We fix the broken system so the mistake cannot happen again. | After an unexpected AWS outage crashes an Amazon flash sale, the engineering team holds a blameless post-mortem to add automated checks in GitHub Actions instead of pointing fingers at the junior developer who deployed the code. |
