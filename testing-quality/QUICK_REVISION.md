# Testing Quality — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **2 guides** in `testing-quality/`.

## 01. Testing Pyramid, Slice Tests, Testcontainers & Contract Testing

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How should you balance Unit, Slice, Integration, and Contract Tests in microservices?** | Testing a car isn't driving it 500 miles on every bolt change — you bench-test individual parts (unit), test the engine block (slice), test fuel flow with real petrol (Testcontainers), and verify plugs fit the sockets (contract tests). | Large microservice orgs (Spotify, Shopify, Swiggy) run Pact contract tests in CI so the Payment team can't silently rename `amount` to `totalAmount` and break the Order team. |
| **Q2. Why is H2 a dangerous substitute for PostgreSQL in integration tests?** | Practicing swimming in a bathtub doesn't prepare you for ocean waves — H2 hides real SQL syntax, indexing, and locking bugs that only real PostgreSQL reveals. | Every serious Spring Boot team pairs `@DataJpaTest` + `@AutoConfigureTestDatabase(replace = NONE)` + Testcontainers + `@DynamicPropertySource` in GitHub Actions. |

## 02. ArchUnit, Mutation Testing, Load Testing & Chaos Engineering

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does ArchUnit prevent architectural decay automatically in CI?** | ArchUnit is like a building inspector who automatically fails a PR if someone wires plumbing directly through the living room wall instead of behind the drywall. | Modular monoliths and Clean/Hexagonal Java teams enforce package boundaries in every pull request without relying on exhausted human code reviewers. |
| **Q2. Why is 90% code coverage misleading, and how does Mutation Testing (PITest) expose weak tests?** | Reading a book with your eyes moving counts as 100% coverage; mutation testing swaps words inside the book to see if you were actually paying attention. | Critical fintech pricing, tax, and discount engines run PITest nightly to guarantee tests catch off-by-one and rounding bugs before release. |
| **Q3. Load Testing (k6 / Gatling) & Chaos Engineering — what is "Coordinated Omission"?** | Testing a fire alarm once while installing it proves nothing — chaos drills simulate a small controlled smoke test so you trust the sprinklers during a real fire. | Netflix (Chaos Monkey), Amazon GameDays, and payment platforms run regular pod-kill and latency-injection drills before mega sales like Prime Day or Big Billion Days. |
