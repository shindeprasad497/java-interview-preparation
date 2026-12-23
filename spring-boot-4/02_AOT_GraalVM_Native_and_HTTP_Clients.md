# 02. Spring AOT, GraalVM Native Images & Modern HTTP Clients

> **Navigation**: [Spring Boot 4 Index](README.md) | [Previous: Boot 4 Migration](01_Boot_4_Framework_7_Migration.md)

---

### Q1. How does Spring AOT work, and when should you choose GraalVM Native vs. JVM + AOT Cache?
**Answer:**
Spring AOT shifts bean discovery, auto-configuration evaluation, and proxy generation from **runtime startup → build time**.

| Option | Startup Time | Idle RAM | Peak Throughput | Build Time | Best Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Standard JVM** | 2–6s | 250–500 MB | **Highest (JIT C2)** | Seconds | Long-running high-RPS APIs |
| **JVM + Java 25 AOT Cache** | ~0.8–1.8s | 200–400 MB | **Highest (JIT C2)** | Fast | Best general K8s sweet spot! |
| **GraalVM Native Image** | **~50–150 ms** | **~40–90 MB** | Slightly lower peak | Minutes (high RAM) | Serverless / Lambda / scale-to-zero |

> [!TIP]
> **Senior Nuance:** Most high-throughput microservices do **NOT** need GraalVM Native — **Java 25 AOT Cache (`-XX:AOTCache`) + Compact Object Headers** gives huge startup/RAM wins while keeping full C2 JIT peak throughput!

> **💡 Simple Explanation:** Spring AOT is like preparing your entire lunchbox the night before so you can just grab and go in the morning, instead of cooking everything fresh while you are already starving. GraalVM Native makes the lunchbox even smaller and faster to open, but it takes much longer to pack it the night before compared to just using a ready-made kit.
>
> **🌍 Real-World Use Case:** Use GraalVM Native for AWS Lambda or serverless functions that need to start instantly to handle sporadic traffic. For high-traffic microservices on Kubernetes, use the JVM with AOT Cache for a balance of fast starts and maximum performance.

---

### Q2. Why do libraries crash inside GraalVM Native Images and how do `RuntimeHints` fix them?
**Answer:**
GraalVM performs **closed-world static analysis** at build time — anything loaded dynamically via **reflection, dynamic proxies, classpath resources, or JNI** gets stripped unless explicitly registered via `RuntimeHintsRegistrar` (`@ImportRuntimeHints`).

```java
public class MyHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(RuntimeHints hints, ClassLoader cl) {
        hints.reflection().registerType(PaymentDto.class, MemberCategory.INVOKE_DECLARED_CONSTRUCTORS);
        hints.resources().registerPattern("prompts/*.txt");
    }
}
```

> [!TIP]
> Test native behavior early via CI **Testcontainers + native build smoke tests** — reflection failures only appear at runtime if missed!

> **💡 Simple Explanation:** GraalVM acts like a strict security guard at a building who clears out anything that is not bolted down, meaning it deletes dynamic code parts it thinks you are not using. RuntimeHints are like giving that guard an explicit list of items you plan to use later, so he knows not to throw your keys or important tools away.
>
> **🌍 Real-World Use Case:** If you are using a library like Hibernate or Jackson that uses reflection to inspect your data objects at runtime, you must provide hints so the application does not crash when it tries to look up those classes in the final native image.

---

### Q3. `RestClient` + `@HttpExchange` vs. `WebClient` — which HTTP client should you pick today?
**Answer:**
- **`RestClient` (Synchronous, fluent):** Default choice for **Java 21–25 Virtual Threads** (`spring.threads.virtual.enabled=true`) — readable imperative code, full stack traces, zero reactive complexity!
- **`@HttpExchange` (Declarative interface):** Clean OpenFeign-style replacement built right into Spring Framework — generates proxies over `RestClient` or `WebClient`.
- **`WebClient` (Reactive / non-blocking):** Reserve for **SSE streaming**, WebFlux apps, or advanced backpressure pipelines.

> [!TIP]
> Always set **explicit connect & read timeouts** on every HTTP client — default infinite read timeouts cause cascading thread exhaustion during downstream hangs!

> **💡 Simple Explanation:** Think of RestClient like walking up to a coffee shop counter and ordering directly, while WebClient is like a busy conveyor belt handling dozens of orders at once. For everyday tasks with Java's virtual threads, the simple counter service is much easier to manage without getting overwhelmed.
>
> **🌍 Real-World Use Case:** When building a Spring Boot backend for a Zomato food delivery app, you can use RestClient with declarative interfaces to cleanly fetch restaurant menus and payment status without dealing with complex reactive streams.
