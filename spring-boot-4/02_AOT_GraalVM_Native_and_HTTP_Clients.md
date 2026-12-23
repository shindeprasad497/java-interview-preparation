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

---

### Q3. `RestClient` + `@HttpExchange` vs. `WebClient` — which HTTP client should you pick today?
**Answer:**
- **`RestClient` (Synchronous, fluent):** Default choice for **Java 21–25 Virtual Threads** (`spring.threads.virtual.enabled=true`) — readable imperative code, full stack traces, zero reactive complexity!
- **`@HttpExchange` (Declarative interface):** Clean OpenFeign-style replacement built right into Spring Framework — generates proxies over `RestClient` or `WebClient`.
- **`WebClient` (Reactive / non-blocking):** Reserve for **SSE streaming**, WebFlux apps, or advanced backpressure pipelines.

> [!TIP]
> Always set **explicit connect & read timeouts** on every HTTP client — default infinite read timeouts cause cascading thread exhaustion during downstream hangs!
