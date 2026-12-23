# Master Quick Revision Checklist & Pre-Interview Cheat Sheet

> **Navigation**: [Master Index](README.md) | [Study Roadmap](STUDY_ROADMAP.md)

The **1-page master cheat sheet** spanning all **17 sections (300+ topics)**. For topic-by-topic tables with **💡 Simple Explanations** and **🌍 Real-World Use Cases**, jump straight to the per-section revision cards below!

---

## ⚡ Per-Section Quick Revision Cheat Sheets (All 17 Folders)

| Section | Cheat Sheet | Focus |
| :--- | :--- | :--- |
| **Core Java (8 → 27)** | [core-java/QUICK_REVISION.md](core-java/QUICK_REVISION.md) | Basics, Collections, Java 21–27, Spot-the-Bug |
| **Concurrency & JVM** | [concurrency-jvm/QUICK_REVISION.md](concurrency-jvm/QUICK_REVISION.md) | JMM, Executors, Virtual Threads, GC, Dumps |
| **DSA Internals & Coding** | [dsa/QUICK_REVISION.md](dsa/QUICK_REVISION.md) | Hashing, Trees, B+Tree, Heaps, Graphs, Sorting, DP |
| **Design Patterns & Leadership** | [design-patterns/QUICK_REVISION.md](design-patterns/QUICK_REVISION.md) | SOLID, GoF in Spring, ADRs, Modernization |
| **Spring Ecosystem** | [spring-ecosystem/QUICK_REVISION.md](spring-ecosystem/QUICK_REVISION.md) | IoC/AOP, Boot 3, Web, Security 6, Batch, Modulith, Gateway |
| **Spring Boot 4** | [spring-boot-4/QUICK_REVISION.md](spring-boot-4/QUICK_REVISION.md) | Boot 4 / Framework 7, Jackson 3, JSpecify, AOT/GraalVM |
| **Databases & Caching** | [databases-caching/QUICK_REVISION.md](databases-caching/QUICK_REVISION.md) | JPA/Hibernate, SQL Tuning, Locking, Flyway, Redis |
| **Distributed Systems** | [distributed-systems/QUICK_REVISION.md](distributed-systems/QUICK_REVISION.md) | Kafka, RabbitMQ, DDD, Saga/Outbox, Scale, Incidents |
| **System Design Blocks** | [system-design/QUICK_REVISION.md](system-design/QUICK_REVISION.md) | Rate Limiters, UUID v7/Snowflake, Quorums, Protocols, CDN |
| **DevOps & Security** | [devops-security/QUICK_REVISION.md](devops-security/QUICK_REVISION.md) | Observability, Docker/K8s, OWASP, CI/CD |
| **Networking & Linux OS** | [networking-os/QUICK_REVISION.md](networking-os/QUICK_REVISION.md) | TCP, HTTP/3 (QUIC), TLS 1.3, `epoll`, zero-copy, cgroups |
| **AI Engineering** | [ai-engineering/QUICK_REVISION.md](ai-engineering/QUICK_REVISION.md) | Spring AI 2.0, Agentic AI, HNSW Vector DBs, MCP/A2A |
| **LLD Case Studies** | [lld-case-studies/QUICK_REVISION.md](lld-case-studies/QUICK_REVISION.md) | Parking Lot, Elevator, Splitwise, BookMyShow, Notifications |
| **Testing & Quality** | [testing-quality/QUICK_REVISION.md](testing-quality/QUICK_REVISION.md) | Testcontainers, Pact, ArchUnit, PITest, k6/Chaos |
| **AWS Cloud Essentials** | [cloud-aws/QUICK_REVISION.md](cloud-aws/QUICK_REVISION.md) | ECS/EKS/Lambda, S3, SQS/SNS, Aurora, DynamoDB, IAM/VPC |
| **Comparisons & Trade-Offs** | [api-comparison-series/QUICK_REVISION.md](api-comparison-series/QUICK_REVISION.md) | Java/Go/Kotlin/Python, Modulith, SQL vs NoSQL, Sync vs Async |
| **Behavioral & Staff STAR** | [behavioral-star/QUICK_REVISION.md](behavioral-star/QUICK_REVISION.md) | Outage RCA, Conflict/ADR, Tech Debt ROI, Mentorship |

---

## 1. Master Encyclopedia of Spring & Java Annotations

> **Full 70+ Annotation Guide (with code, gotchas, analogies & use cases):** [spring-ecosystem/08_Complete_Spring_Boot_Annotations_Guide.md](spring-ecosystem/08_Complete_Spring_Boot_Annotations_Guide.md)

```
+-----------------------------------------------------------------------------------+
|                        SPRING ANNOTATIONS TAXONOMY                                |
+-----------------------------------------------------------------------------------+
| 1. Core DI & IoC     : @Component, @Bean, @Primary, @Qualifier, @Lazy, @Order     |
| 2. Web & REST        : @RestController, @PathVariable, @RequestParam, @HttpExchange|
| 3. Validation        : @Valid, @Validated, @NotNull, @NotBlank, @Size             |
| 4. Caching           : @Cacheable, @CachePut, @CacheEvict, @Caching, @CacheConfig |
| 5. Transactions & JPA: @Transactional, @Query, @EntityGraph, @Lock, @Version      |
| 6. Async & Schedules : @Async, @Scheduled, @EnableAsync, @EnableScheduling        |
| 7. Security          : @PreAuthorize, @PostAuthorize, @AuthenticationPrincipal    |
| 8. Spring AI & MCP   : @Tool, @McpTool, @McpToolParam, @McpResource, @McpPrompt   |
| 9. Null-Safety (Boot4): @NullMarked, @Nullable (JSpecify)                         |
+-----------------------------------------------------------------------------------+
```

### 🔷 Core IoC, Cache, REST, JPA & Security (At a Glance)
| Group | Key Annotations | Remember This! |
| :--- | :--- | :--- |
| **IoC / DI** | `@Primary`, `@Qualifier`, `@Lazy`, `@DependsOn`, `@Scope` | `@Qualifier` overrides `@Primary`; lower `@Order` runs first; `@Lazy` breaks circular deps |
| **Cache** | `@Cacheable`, `@CachePut`, `@CacheEvict`, `@Caching` | `@Cacheable` skips method on HIT; `@CachePut` always runs & refreshes |
| **REST** | `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`, `@Valid` | Return RFC 7807 `ProblemDetail` for consistent API errors |
| **JPA / Tx** | `@Transactional`, `@Modifying`, `@EntityGraph`, `@Lock`, `@Version` | Default rollback = unchecked only; use `rollbackFor = Exception.class` |
| **Async / Sec** | `@Async`, `@Scheduled`, `@PreAuthorize`, `@AuthenticationPrincipal` | Self-invocation (`this.method()`) bypasses Spring AOP proxies! |
| **AI / Boot 4** | `@Tool`, `@McpTool`, `@NullMarked`, `@Nullable` | Enforce RBAC/tenant checks inside `@McpTool` Java code — never trust prompts alone |

> **💡 Simple Explanation:** Think of Spring annotations as traffic signs around your code — they tell Spring *who goes first* (`@Order`), *who shares a lane* (`@Scope`), *when to reuse cached shortcuts* (`@Cacheable`), and *when to check a security badge* (`@PreAuthorize`).
>
> **🌍 Real-World Use Case:** Payment and e-commerce backends (UPI/Razorpay/Amazon) combine `@Qualifier`, `@Transactional`, `@Version`, `@Cacheable`, and `@PreAuthorize` on every critical checkout endpoint.

---

## 2. Essential Formulas, Numbers & JDK Internals

```
+-----------------------------------------------------------------------------------+
|                    SENIOR ENGINEERING FORMULA & NUMBER CHEAT SHEET                |
+-----------------------------------------------------------------------------------+
| 1. HikariCP Pool Size     : (CPU Cores * 2) + Effective Spindles (SSD = 1)        |
| 2. CPU-Bound Thread Pool  : CPU Cores + 1                                         |
| 3. I/O-Bound Thread Pool  : CPU Cores * (1 + WaitTime / ServiceTime)              |
| 4. Little's Law           : L = λ * W (In-flight items = Throughput × Latency)    |
| 5. HashMap Bucket Index   : (Capacity - 1) & Hash  (load factor = 0.75)           |
| 6. HashMap Treeification  : Bucket >= 8 AND Capacity >= 64 (untreeify < 6)        |
| 7. ArrayList Growth       : 1.5x  (oldCapacity + (oldCapacity >> 1))              |
| 8. Quorum Strong Overlap  : R + W > N  (e.g., N=3 -> W=2, R=2)                    |
| 9. Container JVM Heap     : -XX:MaxRAMPercentage=70.0 (leave 25-30% off-heap!)    |
| 10. RRF Hybrid RAG Score  : Σ 1 / (60 + rank_r(d))                                |
| 11. Integer Cache Range   : -128 to 127                                           |
| 12. Arrays.sort() JDK     : int[] = Dual-Pivot QuickSort | Object[] = TimSort     |
| 13. Binary Search Mid     : low + ((high - low) >>> 1)  (overflow-safe)           |
| 14. Snowflake ID Layout   : 1 sign | 41 timestamp | 10 worker | 12 sequence       |
+-----------------------------------------------------------------------------------+
```

---

## 3. 25 Rapid-Fire Senior Interview Gotchas

### Core Java, Concurrency & JVM
1. **Integer Cache Trap:** `Integer` `100 == 100` is `true`, `200 == 200` is `false` — always use `.equals()`.
2. **Java Is Strictly Pass-by-Value:** Object references are copied by value; reassigning doesn't alter the caller's pointer.
3. **`Optional.orElse()` Eager Trap:** Always evaluates its argument even on non-empty `Optional` — use `orElseGet(Supplier)`.
4. **`finally` Return Trap:** A `return` inside `finally` silently swallows any exception from `try`/`catch`.
5. **Mutable `HashMap` Keys:** Mutating fields used in `hashCode()` after insertion orphans entries — use immutable `record`s.
6. **`Arrays.asList()` vs `List.of()`:** `asList` is fixed-size & allows `null`; `List.of` is truly immutable & throws NPE on `null`.
7. **`ThreadLocal` Leak vs `ScopedValue`:** Always `.remove()` in `finally` — or prefer immutable, zero-leak **`ScopedValue` (Java 25 JEP 506)**.
8. **Virtual Thread Pinning:** Java 21–23 pins on `synchronized` (fix: `ReentrantLock`). **Java 24+ (JEP 491)** eliminates `synchronized` pinning (native/JNI can still pin).
9. **Never Pool Virtual Threads:** Spawn per task via `Executors.newVirtualThreadPerTaskExecutor()`.
10. **Java 25–27 Free Wins:** Enable `-XX:+UseCompactObjectHeaders` on Java 25 (default in Java 27 JEP 534) + AOT Cache (`-XX:AOTCache`) for faster startup & 10–20% smaller heaps.

### Spring, Databases & Distributed Systems
11. **Spring AOP Self-Invocation:** `this.method()` bypasses the proxy — `@Transactional`, `@Cacheable`, and `@Async` silently do nothing.
12. **`@Transactional` Rollback Default:** Unchecked exceptions only — add `rollbackFor = Exception.class` for checked exceptions.
13. **OSIV Anti-Pattern:** Set `spring.jpa.open-in-view=false` so DB connections aren't held during HTTP/JSON rendering.
14. **Leftmost Prefix Rule:** Composite index `(A, B, C)` cannot accelerate filters on *only* `B` or `C`.
15. **Deep Pagination:** Replace `OFFSET 1000000` with **Seek/Keyset Pagination** (`WHERE id > last_id LIMIT 10`).
16. **UUID v4 vs UUID v7:** Random UUID v4 fragments B+Tree indexes; time-ordered **UUID v7** keeps inserts append-friendly.
17. **Zero-Downtime DB Migrations:** Use **Expand-Contract** + `CREATE INDEX CONCURRENTLY` + keyset backfills.
18. **Kafka Rebalance Storms:** Use **`CooperativeStickyAssignor`** instead of eager stop-the-world rebalances.
19. **Dual-Write Danger:** Never call `repo.save()` + `kafka.send()` directly — use **Transactional Outbox + Debezium CDC**.
20. **Cache Failures:** Penetration → **Bloom Filter**; Avalanche → **TTL Jitter**; Hot-Key/Stampede → **mutex/request coalescing**.

### Cloud, Networking, DSA & AI Engineering
21. **K8s `OOMKilled` (Exit 137):** Kernel kills containers when total RSS (Heap + Metaspace + Direct + Stacks) exceeds limit — leave 25–30% off-heap headroom & keep `preStop` sleep for zero-downtime drains.
22. **HTTP/2 + L4 LB Pinning:** L4 balances per TCP socket, pinning all multiplexed gRPC/HTTP/2 calls to 1 pod — use L7 or client-side LB.
23. **Top-K Streams:** Use a **Min-Heap of size `K`** ($O(N \log K)$ time, $O(K)$ RAM) instead of sorting the entire dataset.
24. **Spring AI 2.0 & Tool Security:** Targets **Boot 4 / Framework 7 / Jackson 3 / JSpecify**; extracts recursive tool loop into **`ToolCallingAdvisor`**; enforce tenant RBAC inside `@Tool`/`@McpTool` Java code + `SafeGuardAdvisor`.
25. **RAG & Prompt Caching:** Fix bad RAG by inspecting **retrieval/chunking** first (Hybrid Search + RRF); keep **static instructions at the TOP** of prompts (never put `LocalDateTime.now()` on line 1!) to maximize prefix-cache hits.

---

> **Return to Master Index**: [README.md](README.md) · **Full Study Plan**: [STUDY_ROADMAP.md](STUDY_ROADMAP.md)
