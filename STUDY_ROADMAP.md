# Study Roadmap — Complete 17-Track Senior Engineering Blueprint

> **Navigation**: [Master Index](README.md) | [Master Quick Revision](QUICK_REVISION.md) | [Start Day 1: Java Basics](core-java/01_Java_Basics_Foundations.md)

---

## 🎯 How This Repository Is Organized
All **300+ interview topics** are grouped into **17 modular folders**, each numbered sequentially (`01_`, `02_`, `03_...`) with its own `README.md` index and `QUICK_REVISION.md` cheat sheet. Every topic includes **deep internals**, code snippets, **💡 Simple Explanations (everyday analogies)**, and **🌍 Real-World Use Cases**.

```
+-----------------------------------------------------------------------------------+
|                        8-WEEK SENIOR / LEAD PREPARATION PLAN                      |
+-----------------------------------------------------------------------------------+
|  WEEK 1 : Core Java (01-07) & Concurrency / JVM Basics                            |
|  WEEK 2 : Concurrency, Virtual Threads, JVM GC & Diagnostics                      |
|  WEEK 3 : DSA Internals, Data Structures & Coding Challenges                      |
|  WEEK 4 : Design Patterns, Spring Ecosystem & Spring Boot 4                       |
|  WEEK 5 : Databases, JPA, SQL Tuning, Flyway & Redis Caching                      |
|  WEEK 6 : Distributed Systems (Kafka, DDD, Saga, Incidents)                       |
|  WEEK 7 : System Design Blocks, DevOps/K8s, OWASP & Networking/Linux OS           |
|  WEEK 8 : Spring AI 2.0, Agentic AI, Vector DBs, MCP/A2A & Revision Sprint        |
+-----------------------------------------------------------------------------------+
```

---

## 📅 Track-by-Track Curriculum (12 Sections)

### 🟦 Week 1 — [`core-java/`](core-java/README.md) · [Quick Revision](core-java/QUICK_REVISION.md)
- [01 Java Basics & Core Foundations](core-java/01_Java_Basics_Foundations.md) — OOP, `equals`/`hashCode`, pass-by-value, immutability, exceptions
- [02 Strings, Memory & Algorithms](core-java/02_Strings_Memory_Algorithms.md) — Compact Strings, String Pool, string perf
- [03 Collections Framework & Generics](core-java/03_Collections_Framework_Generics.md) — `HashMap`/`ConcurrentHashMap`, PECS, Sequenced Collections
- [04 Modern Java Features (8 → 21 LTS)](core-java/04_Modern_Java_Features_8_to_21.md) — Functional interfaces, Streams, Records, Sealed, Pattern Matching
- [05 Modern Java 22 → 27 (Java 25 LTS)](core-java/05_Java_22_to_27_Latest_Features.md) — Stream Gatherers, Scoped Values, Flexible Constructors, Compact Object Headers, FFM, HTTP/3, Post-Quantum TLS 1.3
- [06 Java I/O, NIO & Netty](core-java/06_Java_IO_NIO_Netty.md) — Channels, Buffers, Selectors, zero-copy `transferTo`, EventLoops
- [07 Tricky Java Spot-the-Bug Challenges](core-java/07_Tricky_Java_Spot_The_Bug_Challenges.md) — `Integer` cache, mutable keys, `orElse()`, `finally`, `List.of()`, `@Transactional`

### 🟩 Week 2 — [`concurrency-jvm/`](concurrency-jvm/README.md) · [Quick Revision](concurrency-jvm/QUICK_REVISION.md)
- [01 Multithreading, JMM & Synchronization](concurrency-jvm/01_Multithreading_JMM_Concurrency.md) — Happens-before, `volatile`, lock escalation, `ThreadLocal` leaks
- [02 Concurrency Primitives & Executors](concurrency-jvm/02_Concurrency_Primitives_Executors.md) — `CountDownLatch`, `Semaphore`, `ThreadPoolExecutor`, `CompletableFuture`
- [03 Virtual Threads (Project Loom)](concurrency-jvm/03_Virtual_Threads_Loom.md) — Carrier threads, pinning & Java 24 JEP 491 fix, anti-patterns
- [04 JVM Architecture, JIT & GC](concurrency-jvm/04_JVM_Architecture_JIT_GC.md) — ClassLoaders, Tiered Compilation, Escape Analysis, G1 vs ZGC
- [05 JVM Troubleshooting & Memory Dumps](concurrency-jvm/05_JVM_Troubleshooting_Dumps_Profiling.md) — 6 OOM types, Thread Dumps, Heap Dumps, container flags

### 🟨 Week 3 — [`dsa/`](dsa/README.md) · [Quick Revision](dsa/QUICK_REVISION.md)
- [01 Arrays, Strings & Hashing Internals](dsa/01_Arrays_Strings_Hashing_Internals.md) — Cache locality, `HashMap` treeification, Consistent Hashing, Bloom Filters
- [02 Linked Lists, Stacks, Queues & Deques](dsa/02_LinkedLists_Stacks_Queues_Deques_Internals.md) — `ArrayDeque` vs `LinkedList`, Ring Buffers, Monotonic Stack/Deque, LRU/LFU
- [03 Trees, BST, Red-Black, B+Tree & Tries](dsa/03_Trees_BST_AVL_RedBlack_BTree_Internals.md) — AVL vs RB, B+Tree disk pages, Radix Tries, Segment/Fenwick, Skip Lists
- [04 Heaps & Priority Queues](dsa/04_Heaps_PriorityQueues_Internals.md) — Flat array math, $O(N)$ `heapify`, `PriorityQueue` quirks, Top-K
- [05 Graphs, Shortest Paths & Union-Find](dsa/05_Graphs_ShortestPaths_UnionFind_Internals.md) — Matrix vs List, BFS/DFS, Kahn's Topological Sort, Dijkstra/Bellman-Ford/A\*, DSU
- [06 Searching, Sorting, DP & Greedy](dsa/06_DynamicProgramming_Greedy_Searching_Sorting_Internals.md) — Binary Search, Dual-Pivot QuickSort vs TimSort, Radix/Counting Sort, DP vs Greedy
- [07 Coding, Data Structures & Concurrency Challenges](dsa/07_Coding_Data_Structures_Problems.md) — 15 classic hands-on Java coding problems

### 🟧 Week 4 — [`design-patterns/`](design-patterns/README.md) · [`spring-ecosystem/`](spring-ecosystem/README.md) · [`spring-boot-4/`](spring-boot-4/README.md)
- **Design Patterns & Leadership** ([Quick Revision](design-patterns/QUICK_REVISION.md)): [01 SOLID & GoF Patterns](design-patterns/01_SOLID_Principles_Design_Patterns.md) · [02 Engineering Leadership & ADRs](design-patterns/02_Engineering_Leadership_ADRs_Clean_Code.md)
- **Spring Ecosystem** ([Quick Revision](spring-ecosystem/QUICK_REVISION.md)): [01 Core/IoC/AOP](spring-ecosystem/01_Spring_Core_IoC_AOP_Internals.md) · [02 Boot 3/Actuator](spring-ecosystem/02_Spring_Boot_3_Internals_Actuator.md) · [03 Web/REST/WebFlux](spring-ecosystem/03_Spring_Web_REST_APIs.md) · [04 Security 6/OAuth2](spring-ecosystem/04_Spring_Security_6_OAuth2.md) · [05 Spring Batch](spring-ecosystem/05_Spring_Batch_ETL_Processing.md) · [06 Spring Modulith](spring-ecosystem/06_Spring_Modulith_Events.md) · [07 Cloud Gateway/Resilience4j](spring-ecosystem/07_Spring_Cloud_Gateway_Resilience.md) · [08 All 70+ Annotations Guide](spring-ecosystem/08_Complete_Spring_Boot_Annotations_Guide.md)
- **Spring Boot 4** ([Quick Revision](spring-boot-4/QUICK_REVISION.md)): [01 Boot 3 → 4 / Framework 7 / JSpecify](spring-boot-4/01_Boot_4_Framework_7_Migration.md) · [02 AOT, GraalVM & HTTP Clients](spring-boot-4/02_AOT_GraalVM_Native_and_HTTP_Clients.md)

### 🟪 Week 5 — [`databases-caching/`](databases-caching/README.md) · [Quick Revision](databases-caching/QUICK_REVISION.md)
- [01 Hibernate & JPA Internals](databases-caching/01_Hibernate_JPA_Internals.md) — Entity lifecycle, L1/L2 cache, N+1 fixes, OSIV hazard
- [02 Database Internals & SQL Tuning](databases-caching/02_Database_Internals_SQL_Tuning.md) — B-Tree indexes, Leftmost Prefix, `EXPLAIN ANALYZE`, Seek pagination
- [03 Transactions, Locking & Isolation](databases-caching/03_Transactions_Locking_Isolation.md) — Rollback rules, Write Skew, Optimistic/Pessimistic, HikariCP sizing
- [04 Database Migrations (Flyway & Liquibase)](databases-caching/04_Database_Migrations_Flyway_Liquibase.md) — Expand-Contract, concurrent indexes, keyset backfills, CI jobs
- [05 Redis Caching & NoSQL Modeling](databases-caching/05_Redis_Caching_Patterns_NoSQL.md) — Penetration/avalanche/stampede, `ZSET`, Cassandra

### 🟫 Week 6 — [`distributed-systems/`](distributed-systems/README.md) · [Quick Revision](distributed-systems/QUICK_REVISION.md)
- [01 Apache Kafka Production Engineering](distributed-systems/01_Apache_Kafka_Production_Engineering.md) — KRaft, Cooperative Sticky, EOS, DLT retries
- [02 RabbitMQ vs. Apache Kafka](distributed-systems/02_RabbitMQ_vs_Kafka_Messaging.md) — Exchanges, DLX, decision matrix
- [03 Microservices Architecture & DDD](distributed-systems/03_Microservices_DDD_Architecture.md) — Aggregates, CQRS, Strangler Fig
- [04 Distributed Transactions: Saga & Outbox](distributed-systems/04_Distributed_Transactions_Saga_Outbox.md) — Saga, Transactional Outbox + Debezium CDC, Redisson
- [05 High-Scale System Design Scenarios](distributed-systems/05_System_Design_High_Scale_Scenarios.md) — Flash Sale, Task Scheduler, Payment Idempotency
- [06 Production Incident Post-Mortems](distributed-systems/06_Production_Incident_PostMortems.md) — HikariCP starvation, 100% CPU dumps, Netty leaks
- [07 Microservices Patterns End-to-End Deep Dive](distributed-systems/07_Microservices_Patterns_End_to_End_Deep_Dive.md) — API Gateway routing, Saga Orchestration/Choreography, Circuit Breaker, Discovery, BFF, Sidecar

### ⬛ Week 7 — [`system-design/`](system-design/README.md) · [`devops-security/`](devops-security/README.md) · [`networking-os/`](networking-os/README.md)
- **System Design Blocks** ([Quick Revision](system-design/QUICK_REVISION.md)): [01 Rate Limiters & ID Generators](system-design/01_Rate_Limiters_ID_Generators_Internals.md) · [02 Partitioning, Replication & Quorums](system-design/02_Partitioning_Replication_Quorums.md) · [03 API Protocols, LB & CDN](system-design/03_API_Protocols_LoadBalancers_CDN.md)
- **DevOps & Security** ([Quick Revision](devops-security/QUICK_REVISION.md)): [01 Observability & Testing](devops-security/01_Observability_Tracing_Testing.md) · [02 Docker & Kubernetes](devops-security/02_Cloud_Docker_Kubernetes.md) · [03 OWASP & Zero-Trust](devops-security/03_Enterprise_Security_OWASP_Java.md) · [04 Build Tools & CI/CD](devops-security/04_Build_Tools_CI_CD_DevOps.md)
- **Networking & Linux OS** ([Quick Revision](networking-os/QUICK_REVISION.md)): [01 TCP, HTTP/3 (QUIC) & TLS 1.3](networking-os/01_TCP_HTTP3_QUIC_and_TLS13.md) · [02 Linux Internals for Java Devs](networking-os/02_Linux_Internals_for_Java_Devs.md)

### 🟥 Week 8 — [`ai-engineering/`](ai-engineering/README.md) · [Quick Revision](ai-engineering/QUICK_REVISION.md) + Final Sprint
- [01 Spring AI 2.0, MCP, RAG & Extensions](ai-engineering/01_Spring_AI_Generative_AI_Guide.md) — `ToolCallingAdvisor`, Modular RAG, `@McpTool`, Guardrails, Evaluators
- [02 Agentic AI & Gen AI Engineering](ai-engineering/02_Agentic_AI_and_GenAI_Engineering.md) — Bounded loops, Prompt Injection, Hybrid RRF, Model Fallback, Semantic Cache, HITL
- [03 Vector DBs, HNSW & RAG Chunking](ai-engineering/03_Vector_Databases_HNSW_and_Chunking.md) — HNSW vs IVF vs Flat, Cosine/Dot/L2, quantization, chunking
- [04 MCP Wire Flow, A2A & Context Engineering](ai-engineering/04_MCP_A2A_and_Context_Engineering.md) — JSON-RPC 2.0, MCP vs A2A, memory tiers, prefix caching

### 🟤 Bonus Senior / Architect Tracks (5 Folders)
- **LLD Case Studies** ([`lld-case-studies/`](lld-case-studies/README.md) · [Quick Revision](lld-case-studies/QUICK_REVISION.md))
- **Testing & Quality** ([`testing-quality/`](testing-quality/README.md) · [Quick Revision](testing-quality/QUICK_REVISION.md))
- **AWS Cloud Essentials** ([`cloud-aws/`](cloud-aws/README.md) · [Quick Revision](cloud-aws/QUICK_REVISION.md))
- **Comparisons & Trade-Offs** ([`api-comparison-series/`](api-comparison-series/README.md) · [Quick Revision](api-comparison-series/QUICK_REVISION.md))
- **Behavioral & Staff STAR** ([`behavioral-star/`](behavioral-star/README.md) · [Quick Revision](behavioral-star/QUICK_REVISION.md))

- **Final Day Sprint:** Review [Master Quick Revision](QUICK_REVISION.md) + scan all 12 per-section `QUICK_REVISION.md` tables!

---

> **Begin Day 1**: [core-java/01_Java_Basics_Foundations.md](core-java/01_Java_Basics_Foundations.md)
