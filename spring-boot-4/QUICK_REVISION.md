# Spring Boot 4 — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **2 guides** in spring-boot-4/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. Spring Boot 3 → 4 & Spring Framework 7 Migration](01_Boot_4_Framework_7_Migration.md)
- [02. Spring AOT, GraalVM Native Images & Modern HTTP Clients](02_AOT_GraalVM_Native_and_HTTP_Clients.md)

---

## 01. Spring Boot 3 → 4 & Spring Framework 7 Migration

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. What are the biggest architectural changes in Spring Boot 4 & Spring Framework 7?** | Think of this like cleaning out a cluttered garage and organizing tools into small, labeled boxes instead of one giant junk pile. It makes finding things faster and prevents the whole system from becoming heavy and sluggish. | This helps apps like Netflix start up faster and reduces memory usage on cloud servers, making your streaming experience smoother. |
| **Q2. Why did Spring standardize on JSpecify over JSR-305 or JetBrains `@Nullable`?** | Imagine everyone in an office speaking different languages, which causes constant confusion. JSpecify is like establishing one universal company language so everyone finally understands exactly what is being asked. | This helps banking apps prevent sudden system crashes by catching potential missing data errors while the code is being written, rather than after it is released to users. |
| **Q3. How do you plan a zero-downtime upgrade from Spring Boot 3.x to 4.x in production?** | It is like renovating a busy restaurant while it is still open by working on one small section at a time. You check everything in a test kitchen first, then slowly invite guests into the new area while keeping the main dining room running perfectly. | This allows high-traffic services like Swiggy or Zomato to update their internal systems without interrupting your food order flow. |

**Senior Gotchas & Tips:**
- **Migration Trap:** Mixing Jackson 2 annotations/transitive libs with Jackson 3 in Spring Boot 4 breaks custom serializers silently — audit `mvn dependency:tree` and BOM convergence first!
- Pair `@NullMarked` with **NullAway** (Error Prone) in CI to turn `NullPointerException` bugs into **compile-time errors**!
- Always keep **database schema migrations backward-compatible** during framework upgrades so rollback takes 30 seconds instead of a panic restore!

## 02. Spring AOT, GraalVM Native Images & Modern HTTP Clients

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does Spring AOT work, and when should you choose GraalVM Native vs. JVM + AOT Cache?** | Spring AOT is like preparing your entire lunchbox the night before so you can just grab and go in the morning, instead of cooking everything fresh while you are already starving. GraalVM Native makes the lunchbox even smaller and faster to open, but it takes much longer to pack it the night before compared to just using a ready-made kit. | Use GraalVM Native for AWS Lambda or serverless functions that need to start instantly to handle sporadic traffic. For high-traffic microservices on Kubernetes, use the JVM with AOT Cache for a balance of fast starts and maximum performance. |
| **Q2. Why do libraries crash inside GraalVM Native Images and how do `RuntimeHints` fix them?** | GraalVM acts like a strict security guard at a building who clears out anything that is not bolted down, meaning it deletes dynamic code parts it thinks you are not using. RuntimeHints are like giving that guard an explicit list of items you plan to use later, so he knows not to throw your keys or important tools away. | If you are using a library like Hibernate or Jackson that uses reflection to inspect your data objects at runtime, you must provide hints so the application does not crash when it tries to look up those classes in the final native image. |
| **Q3. `RestClient` + `@HttpExchange` vs. `WebClient` — which HTTP client should you pick today?** | Think of RestClient like walking up to a coffee shop counter and ordering directly, while WebClient is like a busy conveyor belt handling dozens of orders at once. For everyday tasks with Java's virtual threads, the simple counter service is much easier to manage without getting overwhelmed. | When building a Spring Boot backend for a Zomato food delivery app, you can use RestClient with declarative interfaces to cleanly fetch restaurant menus and payment status without dealing with complex reactive streams. |

**Senior Gotchas & Tips:**
- **Senior Nuance:** Most high-throughput microservices do **NOT** need GraalVM Native — **Java 25 AOT Cache (`-XX:AOTCache`) + Compact Object Headers** gives huge startup/RAM wins while keeping full C2 JIT peak throughput!
- Test native behavior early via CI **Testcontainers + native build smoke tests** — reflection failures only appear at runtime if missed!
- Always set **explicit connect & read timeouts** on every HTTP client — default infinite read timeouts cause cascading thread exhaustion during downstream hangs!
