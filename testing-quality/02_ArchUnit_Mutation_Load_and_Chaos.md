# 02. ArchUnit, Mutation Testing, Load Testing & Chaos Engineering

> **Navigation**: [Testing Index](README.md) | [Previous: Testing Pyramid & Pact](01_Testing_Pyramid_and_Contract_Testing.md)

---

### Q1. How does ArchUnit prevent architectural decay automatically in CI?
**Answer:**
**ArchUnit** writes JUnit tests that inspect compiled `.class` bytecode to enforce rules — e.g., *"Controllers must never access Repositories directly"*, *"Domain layer cannot depend on Spring/JPA"*, *"No cyclic package dependencies!"*

```java
@ArchTest
static final ArchRule controllers_skip_repos =
    noClasses().that().resideInAPackage("..controller..")
        .should().dependOnClassesThat().resideInAPackage("..repository..");
```

> **💡 Simple Explanation:** ArchUnit is like a building inspector who automatically fails a PR if someone wires plumbing directly through the living room wall instead of behind the drywall.
>
> **🌍 Real-World Use Case:** Modular monoliths and Clean/Hexagonal Java teams enforce package boundaries in every pull request without relying on exhausted human code reviewers.

---

### Q2. Why is 90% code coverage misleading, and how does Mutation Testing (PITest) expose weak tests?
**Answer:**
Line coverage only proves code **executed** — not that assertions checked anything! **Mutation Testing (PITest)** intentionally injects tiny bugs (mutants like changing `>` to `>=`, or deleting a method call) and checks whether your tests **fail**. Surviving mutants expose missing assertions!

> **💡 Simple Explanation:** Reading a book with your eyes moving counts as 100% coverage; mutation testing swaps words inside the book to see if you were actually paying attention.
>
> **🌍 Real-World Use Case:** Critical fintech pricing, tax, and discount engines run PITest nightly to guarantee tests catch off-by-one and rounding bugs before release.

---

### Q3. Load Testing (k6 / Gatling) & Chaos Engineering — what is "Coordinated Omission"?
**Answer:**
- **Coordinated Omission:** Naive load tools pause sending the next request when the server stalls — **hiding your worst p99/p999 tail latency spikes!** Always use **open-model / arrival-rate** tests (e.g., constant 1,000 RPS in k6/Gatling).
- **Chaos Engineering:** Deliberately inject latency, pod kills, Kafka broker restarts, or Redis timeouts in staging/gamedays to verify circuit breakers, fallbacks, and alerts actually work!

> **💡 Simple Explanation:** Testing a fire alarm once while installing it proves nothing — chaos drills simulate a small controlled smoke test so you trust the sprinklers during a real fire.
>
> **🌍 Real-World Use Case:** Netflix (Chaos Monkey), Amazon GameDays, and payment platforms run regular pod-kill and latency-injection drills before mega sales like Prime Day or Big Billion Days.
