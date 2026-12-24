# Distributed Systems — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **7 guides** in distributed-systems/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. Apache Kafka Production Engineering & Streaming](01_Apache_Kafka_Production_Engineering.md)
- [02. RabbitMQ vs. Apache Kafka: Architecture & Decision Matrix](02_RabbitMQ_vs_Kafka_Messaging.md)
- [03. Microservices Architecture, DDD & CQRS / Event Sourcing](03_Microservices_DDD_Architecture.md)
- [04. Distributed Transactions: Saga Pattern, Outbox & Distributed Locks](04_Distributed_Transactions_Saga_Outbox.md)
- [05. Senior System Design: High-Scale Scenarios, Rate Limiters & Protocols](05_System_Design_High_Scale_Scenarios.md)
- [06. Production Incident Post-Mortems & Live RCA](06_Production_Incident_PostMortems.md)
- [07. Microservices Patterns — Complete End-to-End Deep Dive](07_Microservices_Patterns_End_to_End_Deep_Dive.md)

---

## 01. Apache Kafka Production Engineering & Streaming

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does KRaft replace ZooKeeper in modern Kafka (Kafka 3.x+)?** | Imagine a busy restaurant that used to hire a separate manager just to keep track of table assignments. KRaft brings that organization in-house so the kitchen staff manages the seating plan themselves on a special whiteboard, making things lightning fast and capable of handling millions of tables. | During a massive Amazon flash sale, Kafka easily handles millions of active order partitions without lagging or crashing due to external metadata bottlenecks. |
| **Q2. Why is `CooperativeStickyAssignor` recommended for production?** | Instead of halting an entire restaurant kitchen every time a new waiter joins the team, this strategy lets the existing waiters keep serving their current tables while only a couple of dishes are handed over smoothly. | During a Kubernetes rolling restart of a Swiggy microservice, consumer pods update one by one without causing a sudden pause in food delivery order updates. |
| **Q3. What configurations guarantee Zero Data Loss and Exactly-Once Semantics?** | Think of sending a certified, registered mail where the post office requires a signature from multiple backups and a double-check receipt before marking it as successfully delivered. | In UPI banking apps, these strict settings ensure that money is never deducted twice or lost during network glitches even if a server crashes mid-transaction. |

## 02. RabbitMQ vs. Apache Kafka: Architecture & Decision Matrix

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Detail the 4 RabbitMQ Exchange Types.** | Think of an exchange like a mail sorter at a post office. Direct routing sends a letter to a specific address, Fanout copies the letter to everyone in the neighborhood, Topic sorting uses categories like 'urgent' or 'bills', and Headers delivery checks specific custom labels on the envelope instead of the address. | A payment system uses Direct exchanges to route specific transaction events to the accounting service, while a notification system uses Fanout exchanges to alert all connected mobile and web apps of a new post. |
| **Q2. Compare RabbitMQ vs. Apache Kafka: Which should you choose?** | RabbitMQ is like a busy post office that hands mail directly to you and deletes it once you read it, focusing on getting things delivered fast. Kafka is like a public library record log where events are written in permanent books, allowing you to go back and re-read the entire history whenever you want. | RabbitMQ is perfect for managing individual tasks in a microservices checkout process, while Kafka is used by platforms like Netflix to track and store millions of user watch events for long-term data analysis. |

## 03. Microservices Architecture, DDD & CQRS / Event Sourcing

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Compare Entities vs. Value Objects vs. Aggregate Roots.** | An Entity is like a unique person with an ID, while a Value Object is like a specific color or amount that doesn't need an ID. An Aggregate Root acts like the head manager of a team, ensuring all individual workers follow the same company rules. | In a banking app, the User account is an Entity with a unique ID, while the currency amount is a Value Object, and the Order serves as the Aggregate Root controlling all items in your shopping cart. |
| **Q2. Compare Traditional CRUD vs. Event Sourcing.** | Traditional CRUD is like using an eraser to change a ledger, while Event Sourcing is like keeping a permanent diary of every single action taken. You can see the final total at any time, but you never lose the history of how you got there. | Banking apps use Event Sourcing to keep a perfect audit trail of every deposit and withdrawal, ensuring they can reconstruct your exact balance on any past date if a dispute arises. |
| **Q3. How do you migrate a legacy Monolith to Microservices with Zero Downtime?** | The Strangler Fig pattern is like replacing an old house by building new rooms one by one and slowly moving the family into them. The Anti-Corruption Layer acts like a translator, making sure the new rooms don't get messy habits from the old parts of the house. | Large e-commerce platforms like Amazon use this to slowly move a checkout feature into a separate service without ever stopping customers from placing orders during the transition. |

## 04. Distributed Transactions: Saga Pattern, Outbox & Distributed Locks

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Compare Saga Orchestration vs. Saga Choreography.** | Saga Orchestration is like a restaurant head waiter who tells each chef and waiter exactly what to do next, while Saga Choreography is like a jazz band where musicians listen to each other and play their parts without a conductor. | On Swiggy, an orchestrator coordinates the entire food delivery workflow from restaurant acceptance to delivery partner assignment, ensuring everything happens in the right order. |
| **Q2. How does the Transactional Outbox Pattern solve the Dual-Write Problem?** | Imagine writing a letter and putting it in your home mailbox at the exact same time you record a payment in your ledger, so you never forget to mail it even if your computer crashes right after. | In UPI payment apps, when money is deducted from your bank and an SMS notification needs to be sent, the outbox pattern ensures the alert is never lost even if the notification server crashes. |

## 05. Senior System Design: High-Scale Scenarios, Rate Limiters & Protocols

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Compare Token Bucket, Leaky Bucket, Fixed Window, and Sliding Window.** | Think of this as managing a line at a bank teller. Token bucket lets a few people skip ahead if they have a ticket, while a leaky bucket forces everyone to move at a slow, steady walking pace regardless of the crowd size. | API Gateways like Stripe or AWS use these algorithms to ensure one user doesn't overwhelm the system with too many requests at once. |
| **Q2. How do you prevent overselling during high-concurrency flash sales?** | Instead of checking a master ledger every time a customer buys an item, we use a fast-access sticky note at the front door to quickly see if we still have stock, ensuring we don't accidentally sell more than we have. | During Amazon's Big Billion Day sales, Redis is used as this 'sticky note' to instantly verify stock availability before allowing a transaction to proceed. |
| **Q3. How do you implement a distributed delayed job scheduler without polling DB tables?** | Imagine a digital alarm clock where you stick notes on a rotating wheel based on the time they need to go off. The workers only check the notes due right now, rather than constantly scanning a giant book of all future appointments. | A food delivery app like Zomato uses this to trigger a 'Your order is ready' notification exactly 30 minutes after your order is processed. |
| **Q4. How do you guarantee exact payment idempotency across network timeouts?** | Think of this like giving a unique tracking number to a package; even if the delivery truck gets lost and tries to drop off the same package twice, the receiver checks the number and ignores the duplicate to ensure you are charged only once. | When you pay via UPI or credit card, the app sends a unique key so that even if your internet disconnects during the transaction, the bank knows not to process the same payment twice. |

## 06. Production Incident Post-Mortems & Live RCA

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Incident 1: 504 Gateway Timeouts & HikariCP Pool Starvation** | Imagine a waiter who takes your order, goes to the kitchen to tell the chef, but then stands there holding the kitchen door open while waiting for a phone call outside. No one else can get their food because the door is blocked, even though the kitchen is empty and ready to work. | In banking apps, this happens when a server locks a database connection while waiting for a slow external API response, causing all other incoming customer requests to time out. |
| **Incident 2: 100% CPU Spike & Thread Dump Diagnosis** | Think of this like a person stuck in a never-ending loop trying to solve a complex puzzle that is impossible to finish, with their brain running at max speed the entire time. Because they are working so hard on the broken puzzle, they cannot perform any other tasks like taking orders or answering questions. | This often occurs in web applications when a poorly written regular expression processes a specific input, causing the server to freeze up while trying to calculate the matching pattern indefinitely. |

## 07. Microservices Patterns — Complete End-to-End Deep Dive

See full start-to-end implementations & internals (API Gateway routing, Saga state machine, Circuit Breaker/Bulkhead, Discovery, BFF, Sidecar/Istio, DB-per-Service) in [07_Microservices_Patterns_End_to_End_Deep_Dive.md](07_Microservices_Patterns_End_to_End_Deep_Dive.md).
