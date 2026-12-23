# 01. Testing Pyramid, Slice Tests, Testcontainers & Contract Testing

> **Navigation**: [Testing Index](README.md) | [Master Index](../README.md) | [Next: ArchUnit, Mutation & Chaos](02_ArchUnit_Mutation_Load_and_Chaos.md)

---

### Q1. How should you balance Unit, Slice, Integration, and Contract Tests in microservices?
**Answer:**
- **Unit Tests (~70%):** Fast ms tests with JUnit 5 + Mockito on pure domain logic (no Spring context!).
- **Slice Tests (`@WebMvcTest`, `@DataJpaTest`):** Verify JSON mapping, validation, queries, and security rules without booting the whole app.
- **Integration Tests (Testcontainers):** Test against **real PostgreSQL / Kafka / Redis** (never H2 — SQL dialects, JSONB, and `FOR UPDATE` behave differently!).
- **Consumer-Driven Contract Tests (Pact / Spring Cloud Contract):** Catch breaking API/schema changes between teams **without brittle full-stack E2E environments!**

> **💡 Simple Explanation:** Testing a car isn't driving it 500 miles on every bolt change — you bench-test individual parts (unit), test the engine block (slice), test fuel flow with real petrol (Testcontainers), and verify plugs fit the sockets (contract tests).
>
> **🌍 Real-World Use Case:** Large microservice orgs (Spotify, Shopify, Swiggy) run Pact contract tests in CI so the Payment team can't silently rename `amount` to `totalAmount` and break the Order team.

---

### Q2. Why is H2 a dangerous substitute for PostgreSQL in integration tests?
**Answer:**
H2 lacks PostgreSQL-specific features (`JSONB`, `GIN` indexes, `CREATE INDEX CONCURRENTLY`, partial indexes, exact lock semantics) — tests pass green in CI and **crash immediately in production!** Always use **Testcontainers** with matching DB version (`postgres:16`).

> **💡 Simple Explanation:** Practicing swimming in a bathtub doesn't prepare you for ocean waves — H2 hides real SQL syntax, indexing, and locking bugs that only real PostgreSQL reveals.
>
> **🌍 Real-World Use Case:** Every serious Spring Boot team pairs `@DataJpaTest` + `@AutoConfigureTestDatabase(replace = NONE)` + Testcontainers + `@DynamicPropertySource` in GitHub Actions.
