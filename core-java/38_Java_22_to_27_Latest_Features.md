# 38. Modern Java 22 to 27 (Java 25 LTS, Stream Gatherers, FFM, HTTP/3 & JVM Advances)

> **Navigation**: [Master Index](../README.md) | [Previous: Spring AI Guide](../ai-engineering/36_Spring_AI_Generative_AI_Guide.md) | [Next: Agentic AI & Gen AI Engineering](../ai-engineering/39_Agentic_AI_and_GenAI_Engineering.md)

---

## 📌 Chapter Overview
This module bridges the gap from **Java 21 LTS** to **Java 25 LTS (September 2025)** and the latest short-term feature releases (**Java 26 — March 2026**, **Java 27 — September 2026**). It covers finalized language & API features, major JVM/runtime breakthroughs, preview features to watch for senior interviews, and how they pair directly with **Spring Boot 4 / Spring AI 2.0**.

---

## 1. Release Timeline & Feature Matrix (Java 22 $\rightarrow$ 27)

```
+-----------------------------------------------------------------------------------+
|                    JAVA 22 TO 27 RELEASE EVOLUTION TIMELINE                       |
+-----------------------------------------------------------------------------------+
|  Java 22 (Mar 2024)     : FFM API Final (JEP 454), Unnamed Vars '_' (JEP 456)    |
|  Java 23 (Sep 2024)     : Markdown Doc Comments (JEP 467), ZGC Generational Def.  |
|  Java 24 (Mar 2025)     : Stream Gatherers (JEP 485), VT No-Pinning (JEP 491),    |
|                           Class-File API (JEP 484)                                |
|  Java 25 LTS (Sep 2025) : Scoped Values (506), Flexible Constructors (513),       |
|                           Module Imports (511), Compact Source Files (512),       |
|                           KDF API (510), Compact Object Headers (519),            |
|                           AOT Ergonomics/Profiling (514/515), Gen Shenandoah (521)|
|  Java 26 (Mar 2026)     : HTTP/3 HttpClient (517), AOT Any-GC (516),              |
|                           G1 Sync Reduction (522), Final-Means-Final Prep (500)   |
|  Java 27 (Sep 2026)     : Compact Object Headers by Default (534),                |
|                           G1 Universal Default (523), Post-Quantum TLS 1.3 (527), |
|                           JFR In-Process Data Redaction (536)                     |
+-----------------------------------------------------------------------------------+
```

| Feature | Finalized Version | JEP | Primary Senior Interview Value |
| :--- | :--- | :--- | :--- |
| **Foreign Function & Memory (FFM) API** | Java 22 | JEP 454 | Safe, fast replacement for JNI and `sun.misc.Unsafe` |
| **Unnamed Variables & Patterns (`_`)** | Java 22 | JEP 456 | Cleaner lambdas, catch blocks, and record deconstruction |
| **Stream Gatherers (`Stream.gather`)** | Java 24 | JEP 485 | Custom stateful/windowed intermediate stream operations |
| **Synchronize Virtual Threads w/o Pinning** | Java 24 | JEP 491 | Eliminates carrier thread pinning for `synchronized` blocks |
| **Class-File API** | Java 24 | JEP 484 | Standard bytecode reading/writing without ASM fragility |
| **Scoped Values** | Java 25 LTS | JEP 506 | Safe, immutable replacement for `ThreadLocal` on Virtual Threads |
| **Flexible Constructor Bodies** | Java 25 LTS | JEP 513 | Validate/compute arguments *before* `super()` / `this()` |
| **Module Import Declarations** | Java 25 LTS | JEP 511 | `import module java.base;` eliminates import sprawl |
| **Compact Source Files & Instance `main`** | Java 25 LTS | JEP 512 | Zero-boilerplate scripts, prototypes, and onboarding utilities |
| **Key Derivation Function (KDF) API** | Java 25 LTS | JEP 510 | Standard HKDF support in `javax.crypto` |
| **Compact Object Headers** | Java 25 (opt-in) / 27 (default) | JEP 519 / 534 | Shrinks 64-bit object headers (96-bit $\rightarrow$ 64-bit), lower heap & better cache locality |
| **AOT Cache & Method Profiling** | Java 25 / 26 | JEP 514 / 515 / 516 | Faster startup & warmup (works with any GC in Java 26) |
| **Generational Shenandoah GC** | Java 25 LTS | JEP 521 | Ultra-low-pause GC with generational heap efficiency |
| **HTTP/3 for `HttpClient`** | Java 26 | JEP 517 | Native QUIC/HTTP/3 multiplexed transport without external deps |
| **Post-Quantum Hybrid TLS 1.3** | Java 27 | JEP 527 | Hybrid ML-KEM key exchange against quantum harvest-now-decrypt-later |
| **JFR In-Process Data Redaction** | Java 27 | JEP 536 | Redact PII/secrets inside JFR recordings before leaving the JVM |

---

## 2. Stream Gatherers (Java 24 — JEP 485)

### Q1. What problem do Stream Gatherers solve and how do built-in `Gatherers` work?
**Answer:**
Standard Streams provide fixed intermediate operations (`map`, `filter`, `flatMap`) and extensible *terminal* operations (`collect(Collector)`), but lacked a way to write custom *intermediate* operations (like fixed/sliding windows, stateful folding, or deduplicating consecutive events). **Stream Gatherers** (`Stream.gather(Gatherer)`) fill that gap with a composable 4-function abstraction: **initializer, integrator, combiner, and finisher**.

#### Built-in `java.util.stream.Gatherers`:
- `Gatherers.windowFixed(size)` — non-overlapping batches (e.g., chunking documents or API batch calls).
- `Gatherers.windowSliding(size)` — overlapping sliding windows (e.g., moving averages, anomaly detection).
- `Gatherers.fold(supplier, folder)` — many-to-one stateful reduction *inside* the pipeline.
- `Gatherers.scan(supplier, scanner)` — running accumulation (prefix sums, running balances).
- `Gatherers.mapConcurrent(maxConcurrency, mapper)` — bounded concurrent mapping powered by virtual threads.

```java
import java.util.List;
import java.util.stream.Gatherers;

public class StreamGathererExamples {

    // 1. Batch records into fixed-size chunks for bulk DB / VectorStore writes
    public List<List<String>> batchForEmbedding(List<String> chunks, int batchSize) {
        return chunks.stream()
            .gather(Gatherers.windowFixed(batchSize))
            .toList();
    }

    // 2. Detect spikes over a sliding window of 3 latency metrics (ms)
    public List<Double> movingAverage(List<Integer> latenciesMs) {
        return latenciesMs.stream()
            .gather(Gatherers.windowSliding(3))
            .map(w -> w.stream().mapToInt(Integer::intValue).average().orElse(0.0))
            .toList();
    }

    // 3. Call an external API concurrently with an upper bound using Virtual Threads
    public List<String> enrichConcurrently(List<String> ids) {
        return ids.stream()
            .gather(Gatherers.mapConcurrent(16, this::fetchRemoteMetadata))
            .toList();
    }

    private String fetchRemoteMetadata(String id) {
        return "metadata-" + id;
    }
}
```

> [!TIP]
> **AI & Telemetry Use Case**: `Gatherers.windowFixed` is ideal for batching document chunks before calling an embedding API, and `Gatherers.windowSliding` works naturally for log/metric anomaly detection before escalating context to a Spring AI agent.

> **💡 Simple Explanation:** Think of it like a processing line in a factory where you can now change how items are grouped or bundled as they move down the belt. Instead of just picking or changing items one by one, you can now collect them into small batches or keep a running total as they pass by.
>
> **🌍 Real-World Use Case:** Perfect for grouping order items into specific shipping packages in an e-commerce backend or calculating running totals for a bank account transaction history.

---

## 3. Flexible Constructor Bodies (Java 25 LTS — JEP 513)

### Q2. What changed with constructor rules in Java 25?
**Answer:**
Historically, `super(...)` or `this(...)` had to be the *very first* statement in a constructor, forcing awkward static helper methods just to validate or normalize arguments. **JEP 513** allows statements in the constructor **prologue** (before `super()`/`this()`), as long as they do not read the instance under construction (`this`).

```java
public class PositiveMoney {
    private final long cents;

    public PositiveMoney(long cents) {
        this.cents = cents;
    }
}

public class InvoiceAmount extends PositiveMoney {
    private final String currency;

    public InvoiceAmount(long cents, String currency) {
        // Prologue: validate & normalize BEFORE invoking super()!
        if (cents <= 0) {
            throw new IllegalArgumentException("Invoice amount must be positive: " + cents);
        }
        String normalizedCurrency = Objects.requireNonNull(currency, "currency required")
            .trim()
            .toUpperCase();

        super(cents);
        this.currency = normalizedCurrency;
    }
}
```

**Why it matters in interviews:**
- Prevents partially initialized objects from being passed up into superclass constructors.
- Eliminates redundant static validation helper methods and guarantees superclass invariants are checked *before* subclass fields are even assigned.

> **💡 Simple Explanation:** Previously, you had to be very strict and call the parent constructor as the very first thing you did. Now, you are allowed to check and validate your inputs at the door before officially checking in with the parent constructor.
>
> **🌍 Real-World Use Case:** This is great for validating user registration details or cleaning up input values in a DTO before passing them to the base class constructor.

---

## 4. Scoped Values (Final in Java 25 LTS — JEP 506)

### Q3. Why do `ScopedValue`s replace `ThreadLocal` for Virtual Threads and AI/Multi-Tenant apps?
**Answer:**
`ThreadLocal` is mutable, unbounded in lifetime (memory leak risk if `.remove()` is missed), and expensive to inherit across millions of virtual threads. **`ScopedValue`** (finalized in Java 25) provides **immutable, lexically bounded** context propagation with zero leak risk and near-zero inheritance cost.

```java
import java.lang.ScopedValue;

public final class TenantContext {
    public static final ScopedValue<String> TENANT_ID = ScopedValue.newInstance();
    public static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

    private TenantContext() {}
}

public class TenantAwareService {

    public String handleRequest(String tenantId, String requestId, Runnable work) {
        return ScopedValue.where(TenantContext.TENANT_ID, tenantId)
            .where(TenantContext.REQUEST_ID, requestId)
            .call(() -> {
                // Any nested method — or child thread in StructuredTaskScope — reads safely
                String currentTenant = TenantContext.TENANT_ID.get();
                return executeQueryForTenant(currentTenant);
            });
        // Automatically unbound as soon as call() returns or throws — zero leak!
    }

    private String executeQueryForTenant(String tenantId) {
        return "Scoped result for tenant=" + tenantId;
    }
}
```

| Feature | `ThreadLocal` | `ScopedValue` (Java 25 LTS) |
| :--- | :--- | :--- |
| **Mutability** | Mutable (`.set()` anywhere) | **Immutable** within scope |
| **Lifetime** | Unbounded until `.remove()` | **Lexically bounded** to `run()` / `call()` |
| **Memory Leak Risk** | High on pooled/virtual threads | **Eliminated** (auto-unbounds on exit) |
| **Child Thread Sharing** | Copies entire `ThreadLocalMap` | **O(1) zero-copy sharing** via `StructuredTaskScope` |

> **💡 Simple Explanation:** Think of it as passing a temporary VIP pass down a chain of employees instead of leaving a note on a shared public bulletin board. It is safer, disappears once the job is done, and doesn't get left behind by mistake.
>
> **🌍 Real-World Use Case:** Essential for keeping track of the current logged-in user or a specific request ID across complex microservices without leaking data between concurrent virtual threads.

---

## 5. Module Imports, Compact Source Files & Unnamed Variables

### Q4. How do JEP 511, JEP 512, and JEP 456 reduce Java boilerplate?
**Answer:**

```java
// JEP 511 (Java 25): Import all public types exported by java.base in one line
import module java.base;

// JEP 512 (Java 25): Compact source file + instance main method
void main() {
    var items = List.of("spring-ai", "java-25", "mcp");

    // JEP 456 (Java 22): Unnamed variable '_' for intentionally ignored values
    for (var _ : items) {
        IO.println("Processing item...");
    }

    try {
        Integer.parseInt("not-a-number");
    } catch (NumberFormatException _) {
        IO.println("Fallback triggered");
    }
}
```

> [!NOTE]
> `import module java.base;` is especially useful for clean scripts, prototypes, and domain files. If two imported modules export the same simple class name (e.g., `Date` in `java.util` and `java.sql`), an explicit single-type import resolves the ambiguity.

> **💡 Simple Explanation:** These features act like a shorthand code for common tasks, letting you import everything in one go or use a simple symbol to skip values you do not need. It cleans up the workspace by removing repetitive, unnecessary clutter.
>
> **🌍 Real-World Use Case:** Helps developers write quick scripts for data processing or testing logic without needing to write dozens of lines of setup and import statements.

---

## 6. Foreign Function & Memory (FFM) API (Java 22 — JEP 454)

### Q5. How does FFM replace JNI and `sun.misc.Unsafe`?
**Answer:**
The **FFM API** (`java.lang.foreign`) lets Java allocate, read, and write **deterministic off-heap memory** (`Arena`, `MemorySegment`) and invoke native C libraries (`Linker`, `SymbolLookup`) without writing JNI glue code or risking silent buffer overflows via `Unsafe`.

```java
import java.lang.foreign.*;
import java.lang.invoke.MethodHandle;

public class FfmExample {

    public long nativeStringLength(String text) throws Throwable {
        Linker linker = Linker.nativeLinker();
        SymbolLookup stdlib = linker.defaultLookup();

        // Look up C stdlib function: size_t strlen(const char *s)
        MethodHandle strlen = linker.downcallHandle(
            stdlib.find("strlen").orElseThrow(),
            FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS)
        );

        // Confined Arena deterministically frees off-heap memory when try block exits
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment cString = arena.allocateFrom(text);
            return (long) strlen.invokeExact(cString);
        }
    }
}
```

**AI / High-Performance Relevance:** Direct, zero-copy bindings to local inference engines (llama.cpp, ONNX Runtime, vector similarity kernels) without JNI overhead or native memory leaks.

> **💡 Simple Explanation:** Think of this as a safe, dedicated bridge for Java to talk directly to native machine code without having to use complex, risky translation tools. It keeps the communication fast while ensuring the memory is managed securely and won't crash the program.
>
> **🌍 Real-World Use Case:** Commonly used when a Java application needs to talk directly to high-performance C++ libraries for AI model inference or low-level network communication.

---

## 7. JVM, Runtime, GC & Security Breakthroughs (Java 25–27)

### Q6. What are the biggest production JVM changes from Java 25 LTS through Java 27?
**Answer:**

1. **Compact Object Headers (JEP 519 in Java 25, default in Java 27 — JEP 534)**:
   - Shrinks object headers on 64-bit HotSpot JVMs from **96 bits (12 bytes)** to **64 bits (8 bytes)**.
   - Typical enterprise microservices see **10–20% lower heap usage**, fewer GC cycles, and better CPU L1/L2 cache density — *free performance* for DTO-heavy Spring apps and in-memory embedding caches.
   - Enable on Java 25 LTS with:
     ```bash
     -XX:+UseCompactObjectHeaders
     ```
2. **AOT Cache & Method Profiling (JEP 514, 515 in Java 25; JEP 516 in Java 26)**:
   - Project Leyden AOT ergonomics replace multi-step CDS commands with streamlined startup flags (`-XX:AOTCacheOutput=...`, `-XX:AOTCache=...`) and profile hot methods ahead of time.
   - Dramatically reduces Spring Boot cold-start and warmup time in Kubernetes autoscaling & serverless pods. Java 26 extends AOT object caching to work with **any GC** (including ZGC).
3. **Generational Shenandoah (JEP 521 in Java 25) & G1 Universal Default (JEP 523 in Java 27)**:
   - Generational Shenandoah lowers memory overhead for ultra-low-pause workloads.
   - Java 26 reduces G1 synchronization overhead (JEP 522), and Java 27 makes G1 the default GC across *all* container sizes (removing the legacy Serial GC auto-selection surprise on small pods).
4. **HTTP/3 in Standard `HttpClient` (JEP 517 in Java 26)**:
   - Built-in QUIC/HTTP/3 eliminates head-of-line blocking and lowers latency on lossy mobile/edge networks — directly benefiting Spring `RestClient` and LLM streaming endpoints.
5. **Post-Quantum Hybrid TLS 1.3 (JEP 527 in Java 27) & JFR In-Process Redaction (JEP 536)**:
   - Hybrid ML-KEM key exchange protects TLS 1.3 traffic against future quantum decryption attacks.
   - JFR In-Process Redaction filters PII, tokens, and secrets *before* `.jfr` telemetry exits the process — huge for regulated fintech/healthcare deployments.
6. **Prepare to Make `final` Mean `final` (JEP 500 in Java 26)**:
   - Warns on deep reflection mutating `final` fields (`Field.setAccessible(true)` + `Field.set`), paving the way for stronger immutability and JIT constant-folding optimizations.

> **💡 Simple Explanation:** The JVM is becoming much more efficient, essentially 'trimming the fat' from objects and pre-loading hot code to make apps start faster. It is like an athlete losing weight to run faster and upgrading their backpack to carry more essential items in less space.
>
> **🌍 Real-World Use Case:** Significant for cutting down cloud costs by reducing memory footprint in Kubernetes clusters and speeding up the start times for serverless Spring Boot applications.

---

## 8. Key Preview & Incubator Features to Track (Java 25–27)

### Q7. How does `StructuredTaskScope` evolve in Java 25–27 (JEP 505 / 525 / 533)?
**Answer:**
Unlike the earlier constructor-based preview in Java 21 (`new StructuredTaskScope.ShutdownOnFailure()`), Java 25+ replaced constructors with **`StructuredTaskScope.open(...)`** static factories and decoupled completion policies into the **`Joiner` API**:

```java
import java.time.Duration;
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Joiner;

public record AiContext(String vectorDocs, String userHistory) {}

public class StructuredAiAggregator {

    // Fan-out RAG retrieval + conversation history fetch in parallel with hard timeout
    public AiContext loadContext(String userId, String query) throws InterruptedException {
        try (var scope = StructuredTaskScope.open(
                Joiner.allSuccessfulOrThrow(),
                cf -> cf.withName("ai-context-scope").withTimeout(Duration.ofMillis(400)))) {

            var docsTask = scope.fork(() -> searchVectorStore(query));
            var historyTask = scope.fork(() -> loadUserHistory(userId));

            scope.join(); // Cancels sibling if either fails or 400ms timeout expires!
            return new AiContext(docsTask.get(), historyTask.get());
        }
    }

    // Race primary & fallback LLM providers — return first success, cancel the slower one
    public String generateWithFallback(String prompt) throws InterruptedException {
        try (var scope = StructuredTaskScope.open(Joiner.<String>anySuccessfulResultOrThrow())) {
            scope.fork(() -> callPrimaryLlm(prompt));
            scope.fork(() -> callFallbackLlm(prompt));
            return scope.join();
        }
    }

    private String searchVectorStore(String query) { return "docs"; }
    private String loadUserHistory(String userId) { return "history"; }
    private String callPrimaryLlm(String prompt) { return "primary-response"; }
    private String callFallbackLlm(String prompt) { return "fallback-response"; }
}
```

#### Other Notable Previews/Incubators in Java 25–27:
- **Stable Values / Lazy Constants** (JEP 502 $\rightarrow$ 526 $\rightarrow$ 531): Thread-safe, lazily computed immutable constants eligible for JIT constant folding — ideal for lazy heavyweight clients and prompt templates.
- **Primitive Types in Patterns, `instanceof`, and `switch`** (JEP 507 $\rightarrow$ 530 $\rightarrow$ 532): Enables clean, lossless narrowing checks without manual range boilerplate.
- **PEM Encodings of Cryptographic Objects** (JEP 470 $\rightarrow$ 524 $\rightarrow$ 538): Native API to parse/encode PEM keys and certificates without BouncyCastle.
- **Vector API** (JEP 508 $\rightarrow$ 529 $\rightarrow$ 537, Incubator): SIMD-accelerated floating-point math — directly useful for in-JVM cosine similarity / dot-product scoring over embeddings.

> [!NOTE]
> Remember to mention preview status accurately in interviews: run preview features with `--enable-preview` (and `--add-modules jdk.incubator.vector` for Vector API), and distinguish finalized LTS features (e.g., Scoped Values, Flexible Constructors, Stream Gatherers, JEP 491) from preview features (e.g., Structured Concurrency, Lazy Constants).

---

> **💡 Simple Explanation:** Think of it like hiring a team of kitchen assistants using a modern staffing agency instead of old direct contracts, making it super clean and safe to manage their tasks together.
>
> **🌍 Real-World Use Case:** Fetching user profile details, active orders, and personalized recommendations concurrently in a Swiggy or Zomato backend with a strict overall timeout.

> **Next Chapter**: [39 Agentic AI & Gen AI Engineering](../ai-engineering/39_Agentic_AI_and_GenAI_Engineering.md)
