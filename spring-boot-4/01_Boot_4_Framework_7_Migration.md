# 01. Spring Boot 3 → 4 & Spring Framework 7 Migration

> **Navigation**: [Spring Boot 4 Index](README.md) | [Master Index](../README.md) | [Next: AOT, GraalVM & HTTP](02_AOT_GraalVM_Native_and_HTTP_Clients.md)

---

### Q1. What are the biggest architectural changes in Spring Boot 4 & Spring Framework 7?
**Answer:**
1. **Modularized Auto-Configuration:** Monolithic `spring-boot-autoconfigure` is split into smaller focused starter modules — smaller dependency graphs, cleaner native images, faster classpath scanning.
2. **Jackson 3 Baseline:** Moves from `com.fasterxml.jackson.*` to **`tools.jackson.*`** (`JsonMapper`, immutable builders, safer defaults).
3. **JSpecify Null-Safety:** Portfolio-wide standardized `@Nullable` / `@NullMarked` annotations (compile-time null checking in Java tools & idiomatic Kotlin non-null types!).
4. **Java Baseline & Spring AI 2.0:** Aligns smoothly with Java 21 / **Java 25 LTS** and powers **Spring AI 2.0 GA**.

> [!TIP]
> **Migration Trap:** Mixing Jackson 2 annotations/transitive libs with Jackson 3 in Spring Boot 4 breaks custom serializers silently — audit `mvn dependency:tree` and BOM convergence first!

> **💡 Simple Explanation:** Think of this like cleaning out a cluttered garage and organizing tools into small, labeled boxes instead of one giant junk pile. It makes finding things faster and prevents the whole system from becoming heavy and sluggish.
>
> **🌍 Real-World Use Case:** This helps apps like Netflix start up faster and reduces memory usage on cloud servers, making your streaming experience smoother.

---

### Q2. Why did Spring standardize on JSpecify over JSR-305 or JetBrains `@Nullable`?
**Answer:**
Historically, Java had **6+ incompatible `@Nullable` annotations** (`javax.annotation`, JetBrains, Lombok, Eclipse, SpotBugs, Spring). **JSpecify** defines **one vendor-neutral spec** with formal semantics for generics (`List<@Nullable String>` vs `@Nullable List<String>`) and package-level **`@NullMarked`**.

```java
@NullMarked
package com.example.orders;

// Every param and return is non-null by default unless marked @Nullable!
public interface OrderLookup {
    @Nullable OrderDto findByReference(String referenceId);
}
```

> [!TIP]
> Pair `@NullMarked` with **NullAway** (Error Prone) in CI to turn `NullPointerException` bugs into **compile-time errors**!

> **💡 Simple Explanation:** Imagine everyone in an office speaking different languages, which causes constant confusion. JSpecify is like establishing one universal company language so everyone finally understands exactly what is being asked.
>
> **🌍 Real-World Use Case:** This helps banking apps prevent sudden system crashes by catching potential missing data errors while the code is being written, rather than after it is released to users.

---

### Q3. How do you plan a zero-downtime upgrade from Spring Boot 3.x to 4.x in production?
**Answer:**
1. Upgrade first to the **latest Spring Boot 3.x** minor and clear all deprecation warnings.
2. Run **OpenRewrite** migration recipes for namespace/property/Jackson 3 changes.
3. Verify `spring.jpa.open-in-view`, security filter chains, and Actuator metrics paths in staging.
4. Roll out via **Canary deployment** (5% → 25% → 100%) watching p99 latency, GC pauses, and 5xx rates.

> [!TIP]
> Always keep **database schema migrations backward-compatible** during framework upgrades so rollback takes 30 seconds instead of a panic restore!

> **💡 Simple Explanation:** It is like renovating a busy restaurant while it is still open by working on one small section at a time. You check everything in a test kitchen first, then slowly invite guests into the new area while keeping the main dining room running perfectly.
>
> **🌍 Real-World Use Case:** This allows high-traffic services like Swiggy or Zomato to update their internal systems without interrupting your food order flow.
