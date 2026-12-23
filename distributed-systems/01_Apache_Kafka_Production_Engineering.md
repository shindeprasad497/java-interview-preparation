# 01. Apache Kafka Production Engineering & Streaming

> **Navigation**: [Master Index](../README.md) | [Previous: Redis Caching](../databases-caching/05_Redis_Caching_Patterns_NoSQL.md) | [Next: RabbitMQ vs Kafka](02_RabbitMQ_vs_Kafka_Messaging.md)

---

## 📌 Chapter Overview
This module explores **Apache Kafka 3.x+ (KRaft mode)** internals, partition ordering guarantees, **Cooperative Sticky Rebalance protocols**, Exactly-Once Semantics (EOS), Non-blocking retry topics with **Dead Letter Topics (DLT)**, and **Consumer Lag tuning**.

---

## 1. Apache Kafka Architecture & KRaft Mode

```
+-----------------------------------------------------------------------------------+
|                        APACHE KAFKA TOPIC (4 Partitions)                          |
+-----------------------------------------------------------------------------------+
|  Partition 0: [msg 0][msg 1][msg 2][msg 3] -----> Consumer Instance A             |
|  Partition 1: [msg 0][msg 1][msg 2] ------------> Consumer Instance A             |
|  Partition 2: [msg 0][msg 1] -------------------> Consumer Instance B             |
|  Partition 3: [msg 0][msg 1][msg 2][msg 3][msg 4]-> Consumer Instance C           |
|                                                  (Consumer Group: "orders-group") |
+-----------------------------------------------------------------------------------+
```

### Q1. How does KRaft replace ZooKeeper in modern Kafka (Kafka 3.x+)?
**Answer:**
- **Legacy Kafka with ZooKeeper**: Stored cluster metadata, broker registries, and partition state in an external ZooKeeper cluster. This caused slow metadata synchronization, partition limits (~200k partitions), and dual-system operational overhead.
- **Modern Kafka with KRaft (Kafka Raft Metadata Mode)**:
  - Metadata is stored directly inside an internal, replicated Kafka topic (`@metadata`).
  - Dedicated controller brokers form a **Raft consensus quorum**.
  - Scales to **millions of partitions** with near-instantaneous controller failover recovery.

> **💡 Simple Explanation:** Imagine a busy restaurant that used to hire a separate manager just to keep track of table assignments. KRaft brings that organization in-house so the kitchen staff manages the seating plan themselves on a special whiteboard, making things lightning fast and capable of handling millions of tables.
>
> **🌍 Real-World Use Case:** During a massive Amazon flash sale, Kafka easily handles millions of active order partitions without lagging or crashing due to external metadata bottlenecks.

---

## 2. Consumer Rebalance Protocols: Eager vs. Cooperative Sticky

```
 EAGER REBALANCE (Legacy Stop-the-World):
 [ Consumer A Revokes ALL ] [ Consumer B Revokes ALL ] ---> Reassignment Storm ---> Resume

 COOPERATIVE STICKY ASSIGNOR (Incremental):
 [ Consumer A keeps P0, P1 ] [ Consumer B gives up P3 ONLY ] ---> No global pause!
```

### Q2. Why is `CooperativeStickyAssignor` recommended for production?
**Answer:**
- **Eager Assignor (Default in old versions)**: When a consumer joins/leaves, **all consumers in the group revoke all assigned partitions** and pause consumption (*Stop-The-World* event).
- **Cooperative Sticky Assignor (`CooperativeStickyAssignor`)**:
  - Rebalances partitions incrementally in 2 phases.
  - Unaffected consumers continue processing their existing partitions without interruption.
  - Prevents massive **Rebalance Storms** during Kubernetes pod rolling restarts!

```properties
# application.properties
spring.kafka.consumer.properties.partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

> **💡 Simple Explanation:** Instead of halting an entire restaurant kitchen every time a new waiter joins the team, this strategy lets the existing waiters keep serving their current tables while only a couple of dishes are handed over smoothly.
>
> **🌍 Real-World Use Case:** During a Kubernetes rolling restart of a Swiggy microservice, consumer pods update one by one without causing a sudden pause in food delivery order updates.

---

## 3. Zero Data Loss Producer & Consumer Configurations

### Q3. What configurations guarantee Zero Data Loss and Exactly-Once Semantics?
**Answer:**

#### 1. Producer Reliability:
```properties
# Minimum replicas that must acknowledge write
spring.kafka.producer.acks=all
spring.kafka.producer.properties.enable.idempotence=true # Prevents broker duplicate writes via sequence numbers
spring.kafka.producer.retries=2147483647
spring.kafka.producer.properties.max.in.flight.requests.per.connection=5
# Broker side setting:
# min.insync.replicas=2 (Topic with replication factor 3 requires leader + 1 follower ACK)
```

#### 2. Consumer Reliability:
```properties
spring.kafka.consumer.enable-auto-commit=false # Manual ACK only after DB write succeeds
spring.kafka.consumer.properties.isolation.level=read_committed # Read only committed transactional messages
spring.kafka.consumer.auto-offset-reset=earliest
```

> **💡 Simple Explanation:** Think of sending a certified, registered mail where the post office requires a signature from multiple backups and a double-check receipt before marking it as successfully delivered.
>
> **🌍 Real-World Use Case:** In UPI banking apps, these strict settings ensure that money is never deducted twice or lost during network glitches even if a server crashes mid-transaction.

---

## 4. Non-Blocking Retries & Dead Letter Topics (DLT)

```java
@Service
public class OrderEventConsumer {
    private static final Logger log = LoggerFactory.getLogger(OrderEventConsumer.class);

    // Non-blocking topic-based retry: orders.created-retry-1000, orders.created-retry-2000, orders.created-dlt
    @RetryableTopic(
        attempts = "4",
        backoff = @Backoff(delay = 1000, multiplier = 2.0, maxDelay = 10000),
        dltStrategy = DltStrategy.FAIL_ON_ERROR,
        include = { TransientNetworkException.class, TimeoutException.class }
    )
    @KafkaListener(topics = "orders.created", groupId = "inventory-service")
    public void processOrder(OrderCreatedEvent event, Acknowledgment ack) {
        inventoryService.reserveStock(event);
        ack.acknowledge(); // Commit offset manually
    }

    // Terminal poison-pill handler
    @DltHandler
    public void handleDlt(OrderCreatedEvent event, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
        log.error("Event {} routed to DEAD LETTER TOPIC (DLT). Error: {}", event.orderId(), error);
        alertService.triggerPagerDuty("Kafka DLT Alert", event);
    }
}
```

---

> **Next Chapter**: [25 RabbitMQ vs. Apache Kafka Messaging](02_RabbitMQ_vs_Kafka_Messaging.md)

