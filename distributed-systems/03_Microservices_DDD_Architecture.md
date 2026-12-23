# 03. Microservices Architecture, DDD & CQRS / Event Sourcing

> **Navigation**: [Master Index](../README.md) | [Previous: RabbitMQ vs Kafka](02_RabbitMQ_vs_Kafka_Messaging.md) | [Next: Distributed Transactions](04_Distributed_Transactions_Saga_Outbox.md)

---

## 📌 Chapter Overview
This module explores **Domain-Driven Design (DDD)** in microservices, Tactical DDD patterns (Entities, Value Objects, Aggregate Roots), **CQRS**, **Event Sourcing**, and the **Strangler Fig Monolith Decomposition Pattern**.

---

## 1. Domain-Driven Design (DDD) Tactical Building Blocks

```
+-----------------------------------------------------------------------------------+
|                            AGGREGATE ROOT BOUNDARY                                |
+-----------------------------------------------------------------------------------+
|  +-----------------------------------------------------------------------------+  |
|  |             ORDER AGGREGATE ROOT (Consistency Boundary)                     |  |
|  |  - OrderId id (Entity Identifier)                                           |  |
|  |  - OrderStatus status                                                       |  |
|  |  - Address shippingAddress (Value Object)                                   |  |
|  |  - Money totalAmount (Value Object)                                         |  |
|  |                                                                             |  |
|  |  +---------------------------+       +---------------------------+          |  |
|  |  |  OrderItem (Entity)       |       |  OrderItem (Entity)       |          |  |
|  |  |  - itemId, quantity, price|       |  - itemId, quantity, price|          |  |
|  |  +---------------------------+       +---------------------------+          |  |
|  +-----------------------------------------------------------------------------+  |
|  * Outside services can ONLY access internal entities through the Aggregate Root! |
+-----------------------------------------------------------------------------------+
```

### Q1. Compare Entities vs. Value Objects vs. Aggregate Roots.
**Answer:**

| Concept | Definition | Identity | Mutability | Example |
| :--- | :--- | :--- | :--- | :--- |
| **Entity** | Object with distinct operational identity that persists over time | Explicit ID (`id = 101`) | Mutable state | `User`, `Order`, `Product` |
| **Value Object** | Object that describes characteristics without distinct identity | Identified by **all its attributes** | **100% Immutable** | `Money(amount, currency)`, `Address`, `GeoPoint` |
| **Aggregate Root**| Primary entity that guards a cluster of associated objects and enforces transactional business invariants | Root Entity ID | Controls mutations | `Order` (controls `OrderItem` collections) |

> **💡 Simple Explanation:** An Entity is like a unique person with an ID, while a Value Object is like a specific color or amount that doesn't need an ID. An Aggregate Root acts like the head manager of a team, ensuring all individual workers follow the same company rules.
>
> **🌍 Real-World Use Case:** In a banking app, the User account is an Entity with a unique ID, while the currency amount is a Value Object, and the Order serves as the Aggregate Root controlling all items in your shopping cart.

---

## 2. CQRS & Event Sourcing Architecture

```
                                [ User Action ]
                                       |
                     +-----------------+-----------------+
                     |                                   |
                     v (Command: Write / Update)         v (Query: Read)
             [ Command Service ]                  [ Query Service ]
                     |                                   ^
                     v                                   |
             [ Write Database ]                   [ Read Database ]
         (Normalized / PostgreSQL)            (Denormalized / Elasticsearch)
                     |                                   ^
                     +-----> [ Kafka Event Sync ] -------+
```

### Q2. Compare Traditional CRUD vs. Event Sourcing.
**Answer:**
- **Traditional CRUD**: Mutates records in-place (`UPDATE accounts SET balance = 500 WHERE id = 1`). Overwrites historical state, destroying audit trails.
- **Event Sourcing**: Instead of storing current state, you store an **immutable sequence of domain delta events** (`AccountCreated`, `MoneyDeposited(1000)`, `MoneyDebited(500)`).
  - The current state of an entity is reconstructed by **replaying all past events** from the event store.
  - Provides a 100% accurate, tamper-proof financial audit trail and temporal queries (e.g., *"What was the account state on Nov 15th at 3 PM?"*).

> **💡 Simple Explanation:** Traditional CRUD is like using an eraser to change a ledger, while Event Sourcing is like keeping a permanent diary of every single action taken. You can see the final total at any time, but you never lose the history of how you got there.
>
> **🌍 Real-World Use Case:** Banking apps use Event Sourcing to keep a perfect audit trail of every deposit and withdrawal, ensuring they can reconstruct your exact balance on any past date if a dispute arises.

---

## 3. Monolith Decomposition: Strangler Fig Pattern & ACL

```
 [ Client / Mobile ] ---> [ API Gateway / Reverse Proxy ]
                                /                     \
             (90% Legacy Routes)                       (10% New Microservice Routes)
                      v                                             v
          [ Legacy Monolith App ]                       [ New Order Microservice ]
                      |                                             ^
                      +=======> [ Anti-Corruption Layer (ACL) ] ====+
                                (Translates legacy data models)
```

### Q3. How do you migrate a legacy Monolith to Microservices with Zero Downtime?
**Answer:**
1. **Strangler Fig Pattern**: Introduce an API Gateway in front of the monolith. Gradually carve out domain modules (e.g., `OrderService`) into microservices, routing matching endpoint URLs to the new service while proxying remaining traffic to the legacy monolith.
2. **Anti-Corruption Layer (ACL)**: Implement a translation adapter between the legacy monolith and new microservice to prevent the legacy system's technical debt or messy schemas from polluting the new microservice's clean domain model.

---

> **💡 Simple Explanation:** The Strangler Fig pattern is like replacing an old house by building new rooms one by one and slowly moving the family into them. The Anti-Corruption Layer acts like a translator, making sure the new rooms don't get messy habits from the old parts of the house.
>
> **🌍 Real-World Use Case:** Large e-commerce platforms like Amazon use this to slowly move a checkout feature into a separate service without ever stopping customers from placing orders during the transition.

> **Next Chapter**: [27 Distributed Transactions: Saga & Transactional Outbox](04_Distributed_Transactions_Saga_Outbox.md)

