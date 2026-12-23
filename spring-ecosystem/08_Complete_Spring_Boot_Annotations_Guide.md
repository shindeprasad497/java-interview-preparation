# 08. Complete Spring & Spring Boot Annotations Guide (70+ Annotations)

> **Navigation**: [Spring Ecosystem Index](README.md) | [Previous: Gateway & Resilience4j](07_Spring_Cloud_Gateway_Resilience.md) | [Quick Revision](QUICK_REVISION.md) | [Master Index](../README.md)

---

## 📌 Chapter Overview
A single, complete reference covering **70+ essential Spring, Spring Boot 3/4, JPA, Security, Testing, and Spring AI annotations** — with **what it does, when to use it, clean code examples, senior gotchas, 💡 Simple Explanations, and 🌍 Real-World Use Cases**.

---

### Q1. Stereotype & Core IoC Annotations (`@Component`, `@Service`, `@Repository`, `@Controller`, `@Bean`, `@Configuration`)
**Answer:**

| Annotation | When to Use | Special Behavior / Gotcha |
| :--- | :--- | :--- |
| **`@Component`** | Generic Spring-managed bean (utilities, mappers, helpers) | Base stereotype; others are meta-annotated with it |
| **`@Service`** | Business logic layer | Semantic marker; great target for AOP pointcuts |
| **`@Repository`** | Data-access / DAO layer | **Auto-translates JDBC/JPA exceptions** into Spring's `DataAccessException` hierarchy! |
| **`@Controller` / `@RestController`** | Web MVC / REST API layer | `@RestController` = `@Controller` + `@ResponseBody` (JSON serialization) |
| **`@Configuration`** | Java-based bean definition class | Proxied via CGLIB (`proxyBeanMethods = true`) so calling `@Bean` method returns singleton! |
| **`@Bean`** | Register third-party classes you don't own (e.g., `ObjectMapper`, `RestClient`) | Use on methods inside `@Configuration` |

```java
@Configuration
public class HttpConfig {
    @Bean
    public RestClient paymentRestClient(RestClient.Builder builder) {
        return builder.baseUrl("https://api.payments.example.com").build();
    }
}

@Service
public class OrderService { /* business rules */ }

@Repository
public class OrderDao { /* DB exception translation enabled automatically */ }
```

> **💡 Simple Explanation:** Think of stereotypes like job badges in a company — `@Component` is a general employee badge, `@Service` is Operations, `@Repository` is the Filing Vault (which neatly translates messy paper jams into standard error codes), and `@Bean` is hiring an outside contractor tool like a coffee machine you didn't build yourself.
>
> **🌍 Real-World Use Case:** In an e-commerce backend, `OrderController` (`@RestController`) takes HTTP requests, `OrderService` (`@Service`) applies coupons and stock checks, `OrderDao` (`@Repository`) talks to PostgreSQL, and `@Bean` registers your configured `RedisTemplate` or `RestClient`.

---

### Q2. Dependency Injection, Disambiguation & Lifecycle (`@Autowired`, `@Primary`, `@Qualifier`, `@Lazy`, `@Scope`, `@Order`, `@DependsOn`, `@PostConstruct`, `@PreDestroy`)
**Answer:**

| Annotation | When to Use | Senior Gotcha |
| :--- | :--- | :--- |
| **`@Autowired`** | Inject dependencies *(optional on single constructor!)* | Avoid field injection — breaks unit testing & immutability |
| **`@Primary`** | Default bean when multiple implementations exist | Overridden cleanly by `@Qualifier` |
| **`@Qualifier("name")`** | Pick an exact implementation at injection point | Matches bean name (default lowerCamelCase class name) |
| **`@Lazy`** | Delay creation until first use | Also breaks circular dependencies / AOP self-invocation |
| **`@Scope("prototype")`** | New instance per lookup (`singleton`, `request`, `session`) | Prototype injected into singleton still gets **only 1 instance** unless using `ObjectProvider<T>` |
| **`@Order(1)`** | Sort filters, aspects, `List<T>` injections | Lower number = runs first |
| **`@DependsOn("bean")`** | Enforce initialization order with no direct field ref | Useful for migration/seeders before cache warmers |
| **`@PostConstruct` / `@PreDestroy`** | Run init / cleanup hooks on bean lifecycle | Don't run heavy blocking work in `@PostConstruct` — slows startup & probes |

```java
@Service
public class CheckoutService {
    private final PaymentGateway gateway;
    private final List<OrderValidator> validators; // ordered by @Order

    public CheckoutService(
            @Qualifier("upiPaymentGateway") PaymentGateway gateway,
            List<OrderValidator> validators) {
        this.gateway = gateway;
        this.validators = validators;
    }

    @PostConstruct
    void init() { /* lightweight warmup */ }

    @PreDestroy
    void cleanup() { /* release custom resources */ }
}
```

> **💡 Simple Explanation:** Imagine furnishing an office — `@Primary` picks the default chair brand, `@Qualifier` asks specifically for an ergonomic chair, `@Lazy` waits to buy a projector until the first meeting, `@Order` sets the line order at security, and `@PostConstruct` / `@PreDestroy` are opening the shop lights in the morning and locking up at night.
>
> **🌍 Real-World Use Case:** Razorpay/Stripe payment adapters use `@Primary` for cards and `@Qualifier("upiPaymentGateway")` for UPI flows, while fraud-check filter pipelines execute in deterministic order using `@Order(1)`, `@Order(2)`.

---

### Q3. Spring Boot Auto-Configuration, Properties & Conditionals (`@SpringBootApplication`, `@Value`, `@ConfigurationProperties`, `@Profile`, `@ConditionalOn*`)
**Answer:**

| Annotation | When to Use | Gotcha |
| :--- | :--- | :--- |
| **`@SpringBootApplication`** | Main entry class | Combines `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan` |
| **`@Value("${app.fee:0}")`** | Inject a single scalar property with default | Awkward for 10+ related settings; no nested validation |
| **`@ConfigurationProperties("app.mail")`** | Type-safe, validated immutable config (`record`) | Pair with `@Validated` + Jakarta `@NotBlank` / `@Min` to **fail fast at startup**! |
| **`@Profile("prod")`** | Activate bean only for specific env (`dev`, `prod`) | Avoid scattering business logic across profiles |
| **`@ConditionalOnProperty`** | Feature flags via `application.yml` | `havingValue = "true", matchIfMissing = false` |
| **`@ConditionalOnMissingBean`** | Default starter bean users can override | Core engine behind Spring Boot starters! |
| **`@ConditionalOnClass`** | Activate only if library JAR is on classpath | E.g., enable Redis config only when `Jedis`/`Lettuce` exists |

```java
@ConfigurationProperties(prefix = "app.stripe")
@Validated
public record StripeProps(
    @NotBlank String apiKey,
    @Min(100) int timeoutMs,
    boolean enabled
) {}

@Bean
@ConditionalOnProperty(name = "app.stripe.enabled", havingValue = "true")
public PaymentGateway stripeGateway(StripeProps props) {
    return new StripePaymentGateway(props);
}
```

> **💡 Simple Explanation:** Think of `@ConfigurationProperties` as packing all travel settings neatly into one labeled suitcase (instead of carrying 15 loose `@Value` pockets), and `@ConditionalOn*` as smart switches that only turn on the heater if the room actually has a heater installed and winter mode is enabled.
>
> **🌍 Real-World Use Case:** Multi-environment fintech apps validate API keys and timeouts at boot using `@ConfigurationProperties` + `@Validated`, and toggle new payment providers or beta features safely with `@ConditionalOnProperty` without redeploying code.

---

### Q4. Web MVC, REST APIs & Global Error Handling (`@RequestMapping`, `@GetMapping`/`@PostMapping`, `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`, `@ResponseStatus`, `@RestControllerAdvice`, `@ExceptionHandler`, `@HttpExchange`)
**Answer:**

| Annotation | When to Use | Example Target |
| :--- | :--- | :--- |
| **`@RequestMapping("/api/v1/orders")`** | Base path on controller | Class-level prefix |
| **`@GetMapping` / `@PostMapping` / `@PutMapping` / `@PatchMapping` / `@DeleteMapping`** | HTTP verb routing | Endpoint methods |
| **`@PathVariable`** | Required resource ID in URL path | `/orders/{id}` |
| **`@RequestParam`** | Optional query/filter/pagination values | `?page=0&size=20` |
| **`@RequestHeader`** | Bind HTTP headers (auth, tenant, idempotency key) | `X-Idempotency-Key` |
| **`@RequestBody`** | Deserialize JSON body into DTO/Record via Jackson | `POST` / `PUT` payloads |
| **`@ResponseStatus`** | Explicit HTTP status (`CREATED`, `NO_CONTENT`) | Avoid returning `200 OK` on create! |
| **`@RestControllerAdvice` + `@ExceptionHandler`** | Centralized RFC 7807 `ProblemDetail` errors | Never leak stack traces to clients |
| **`@HttpExchange`** | Declarative typed HTTP client interface | Modern built-in OpenFeign replacement |

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderDto create(
            @RequestHeader("X-Idempotency-Key") String key,
            @Valid @RequestBody CreateOrderRequest req) {
        return orderService.create(req, key);
    }
}

@RestControllerAdvice
public class GlobalErrors {
    @ExceptionHandler(OrderNotFoundException.class)
    public ProblemDetail handleNotFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}
```

> **💡 Simple Explanation:** Web annotations work like a restaurant counter — `@PathVariable` is the table number, `@RequestParam` is *"no onions, extra spicy"*, `@RequestHeader` is your VIP coupon card, `@RequestBody` is your written order slip, and `@RestControllerAdvice` is the manager politely handling mistakes instead of yelling raw kitchen errors.
>
> **🌍 Real-World Use Case:** Swiggy/Zomato APIs read `POST /api/v1/orders` with an `X-Idempotency-Key` header (stopping duplicate charges on flaky mobile networks) and return structured `ProblemDetail` JSON errors via `@RestControllerAdvice`.

---

### Q5. Validation Annotations (`@Valid` vs `@Validated`, `@NotNull`, `@NotBlank`, `@NotEmpty`, `@Size`, `@Email`, `@Min`/`@Max`, `@Positive`, `@Pattern`)
**Answer:**

| Annotation | Rejects `null`? | Rejects `""`? | Rejects `"   "`? | Key Use |
| :--- | :---: | :---: | :---: | :--- |
| **`@NotNull`** | Yes | No | No | Numbers, enums, objects, dates |
| **`@NotEmpty`** | Yes | Yes | No | Collections, arrays, strings |
| **`@NotBlank`** | Yes | Yes | **Yes** | Names, emails, required text fields |
| **`@Valid`** | — | — | — | Triggers nested DTO/controller validation (Jakarta standard) |
| **`@Validated`** | — | — | — | Spring-specific — enables **method param validation** & **validation groups** (`Create.class` vs `Update.class`)! |

```java
public record SignupRequest(
    @NotBlank @Size(min = 2, max = 60) String name,
    @NotBlank @Email String email,
    @Positive int age
) {}
```

> **💡 Simple Explanation:** Think of `@NotNull` as making sure an envelope exists (even if empty), `@NotEmpty` as making sure there's a sheet of paper inside (even if blank), and `@NotBlank` as making sure someone actually wrote real words on the paper!
>
> **🌍 Real-World Use Case:** Signup and KYC forms in fintech apps validate nested address records with `@Valid`, reject whitespace-only names with `@NotBlank`, and use `@Validated(CreateGroup.class)` to require passwords on signup but make them optional on profile update.

---

### Q6. Spring Data JPA, Entities & Transactions (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@OneToMany`, `@ManyToOne`, `@Version`, `@Lock`, `@EntityGraph`, `@Query`, `@Modifying`, `@Transactional`, `@Transient`)
**Answer:**

| Annotation | When to Use | Classic Gotcha |
| :--- | :--- | :--- |
| **`@Entity` / `@Table`** | Map class to DB table (define indexes/unique constraints) | Needs protected/public no-arg constructor |
| **`@Id` / `@GeneratedValue`** | Primary key (`IDENTITY`, `SEQUENCE`, `UUID`) | Avoid `IDENTITY` when you need JDBC batch inserts |
| **`@ManyToOne(fetch = LAZY)`** | Foreign key relationship | **Default is `EAGER`!** Always override to `LAZY`! |
| **`@EntityGraph`** | Fix **N+1 queries** cleanly per repository query | Fetches associations via single `LEFT JOIN` |
| **`@Version`** | **Optimistic locking** (prevents lost updates) | Throws `OptimisticLockException` on conflict |
| **`@Lock(PESSIMISTIC_WRITE)`** | DB row lock (`SELECT ... FOR UPDATE`) | Keep tx tiny to avoid deadlocks/starvation |
| **`@Query` + `@Modifying`** | Bulk JPQL/native `UPDATE`/`DELETE` | Add `clearAutomatically = true` so L1 cache isn't stale! |
| **`@Transactional`** | Atomic DB boundary | Rolls back **only unchecked exceptions** by default; **self-invocation bypasses proxy!** |
| **`@Transient`** | Non-persisted calculated/temporary field | Ignored by Hibernate |

```java
public interface AccountRepo extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findForUpdate(@Param("id") Long id);

    @EntityGraph(attributePaths = {"transactions"})
    Optional<Account> findWithTxById(Long id);
}
```

> **💡 Simple Explanation:** JPA annotations work like a strict bank ledger — `@Transactional` says *"either debit AND credit both happen, or undo everything"*, `@Version` notices if someone edited the page behind your back, and `@EntityGraph` grabs the account + its receipts in one trip instead of making 50 trips.
>
> **🌍 Real-World Use Case:** BookMyShow seat booking uses `@Version` or `@Lock(PESSIMISTIC_WRITE)` to stop two users from booking seat `A12` simultaneously, while order-history screens use `@EntityGraph` to eliminate N+1 SQL bottlenecks.

---

### Q7. Caching Annotations (`@EnableCaching`, `@Cacheable`, `@CachePut`, `@CacheEvict`, `@Caching`, `@CacheConfig`)
**Answer:**

| Annotation | Runs Method? | Updates Cache? | When to Use |
| :--- | :---: | :---: | :--- |
| **`@Cacheable`** | Only on MISS | Yes (on miss) | Read-heavy lookups (`unless = "#result == null"`) |
| **`@CachePut`** | **Always** | Yes | Updates — refresh cache immediately after write |
| **`@CacheEvict`** | Always | Deletes key | Deletes / invalidation (`beforeInvocation = false`) |
| **`@Caching`** | Always | Multiple ops | Evict several related caches in one method |
| **`@CacheConfig`** | Class-level | — | Shared default cache name across service |

```java
@Service
@CacheConfig(cacheNames = "products")
public class ProductService {
    @Cacheable(key = "#id", unless = "#result == null")
    public ProductDto getById(Long id) { return repo.findDto(id); }

    @CachePut(key = "#result.id")
    public ProductDto update(ProductDto dto) { return repo.saveDto(dto); }

    @CacheEvict(key = "#id")
    public void delete(Long id) { repo.deleteById(id); }
}
```

> **💡 Simple Explanation:** Imagine a sticky note on your fridge — `@Cacheable` reads the note first and only checks the pantry if missing, `@CachePut` buys fresh groceries and updates the note, and `@CacheEvict` rips the note off when the food is thrown out.
>
> **🌍 Real-World Use Case:** Amazon/Flipkart product detail pages serve millions of reads from Redis via `@Cacheable`, refresh prices via `@CachePut` on seller edits, and clear deleted SKUs with `@CacheEvict`.

---

### Q8. Async, Scheduling, Events & AOP (`@EnableAsync`, `@Async`, `@EnableScheduling`, `@Scheduled`, `@EventListener`, `@TransactionalEventListener`, `@Aspect`, `@Before`/`@After`/`@Around`)
**Answer:**

| Annotation | When to Use | Critical Gotcha |
| :--- | :--- | :--- |
| **`@Async`** | Offload slow non-critical work to thread pool / virtual threads | Returns `void` or `CompletableFuture<T>`; **self-invocation bypasses proxy!** |
| **`@Scheduled`** | Cron / fixed-rate background jobs | In multi-pod K8s, pair with **ShedLock** so only 1 pod runs each job! |
| **`@EventListener`** | Decoupled in-process domain events | Runs inside publisher's tx by default |
| **`@TransactionalEventListener(AFTER_COMMIT)`** | Publish Kafka/email **only AFTER DB commit succeeds!** | Prevents phantom emails/events when DB rolls back! |
| **`@Aspect` + `@Around`** | Cross-cutting logging, timing, retries, audit trails | Always call `joinPoint.proceed()` and rethrow exceptions! |

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderPlaced(OrderPlacedEvent event) {
    notificationClient.sendReceipt(event.orderId());
}

@Scheduled(cron = "0 0 2 * * *")
@SchedulerLock(name = "cleanupExpiredOtps")
public void purgeOtps() { otpRepo.deleteExpired(); }
```

> **💡 Simple Explanation:** `@Async` is handing a heavy file to a courier while you stay free for customers, `@Scheduled` is a daily office alarm clock, and `@TransactionalEventListener(AFTER_COMMIT)` waits until the receipt is stamped and saved before mailing the customer *"Order Confirmed!"*.
>
> **🌍 Real-World Use Case:** Banking and e-commerce apps emit confirmation emails and Kafka events strictly on `AFTER_COMMIT` so a rolled-back payment never sends a fake success SMS, and protect nightly cleanup cron jobs across K8s replicas with ShedLock.

---

### Q9. Security & Testing Annotations (`@EnableWebSecurity`, `@EnableMethodSecurity`, `@PreAuthorize`, `@PostAuthorize`, `@AuthenticationPrincipal`, `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, `@MockitoBean`, `@Testcontainers`)
**Answer:**

| Annotation | When to Use | Note |
| :--- | :--- | :--- |
| **`@EnableWebSecurity`** | Custom `SecurityFilterChain` bean (Spring Security 6+) | Replaces deprecated `WebSecurityConfigurerAdapter` |
| **`@EnableMethodSecurity` + `@PreAuthorize`** | SpEL RBAC/ownership check *before* method runs | e.g., `@PreAuthorize("hasRole('ADMIN') or #uid == authentication.name")` |
| **`@AuthenticationPrincipal`** | Inject logged-in user/JWT principal directly | Cleaner than calling `SecurityContextHolder` statically |
| **`@SpringBootTest`** | Full integration test (entire context) | Slow — reserve for key end-to-end flows |
| **`@WebMvcTest(OrderController.class)`** | Fast slice test — web/controller layer only | Mocks services; verifies JSON, status codes, `@Valid` |
| **`@DataJpaTest`** | Fast slice test — repositories + JPA only | Auto-rolls back; pair with **Testcontainers** PostgreSQL (not H2!) |
| **`@MockitoBean`** *(Boot 3.4+ / 4)* | Replace bean with Mockito mock in slice/test context | Replaces deprecated `@MockBean`! |

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService orderService; // Spring Boot 3.4+ / 4 standard
}
```

> **💡 Simple Explanation:** Think of `@PreAuthorize` as a bouncer checking your wristband before letting you enter a VIP zone, `@WebMvcTest` as testing just the restaurant's front counter with a fake kitchen, and `@DataJpaTest` as testing just the storage vault without opening the dining room.
>
> **🌍 Real-World Use Case:** Multi-tenant SaaS APIs guard every admin route with `@PreAuthorize`, run hundreds of fast `@WebMvcTest` checks in seconds on every PR, and run real PostgreSQL/Kafka verification via `@DataJpaTest` + Testcontainers before merging.

---

### Q10. Modern Spring Boot 4 & Spring AI / MCP Annotations (`@NullMarked`, `@Nullable`, `@Tool`, `@ToolParam`, `@McpTool`, `@McpToolParam`, `@McpResource`, `@McpPrompt`)
**Answer:**

| Annotation | Library | When to Use |
| :--- | :--- | :--- |
| **`@NullMarked`** | JSpecify (Boot 4 / FW 7) | Marks package/class params & returns **non-null by default** |
| **`@Nullable`** | JSpecify (Boot 4 / FW 7) | Explicitly marks values that may be `null` (works cleanly in Java + Kotlin!) |
| **`@Tool` / `@ToolParam`** | Spring AI | Expose a Spring bean method as an LLM-callable function/tool |
| **`@McpTool` / `@McpToolParam`** | Spring AI MCP | Expose a method as a standardized **Model Context Protocol** tool with auto JSON Schema |
| **`@McpResource`** | Spring AI MCP | Expose read-only context (docs, schemas, logs) to AI hosts |
| **`@McpPrompt`** | Spring AI MCP | Publish reusable prompt templates from an MCP server |

```java
@Component
public class SupportMcpTools {
    @McpTool(name = "getOrderStatus", description = "Return live delivery status by order ID")
    public String getOrderStatus(
            @McpToolParam(description = "Unique order reference", required = true) String orderId) {
        return orderService.liveStatus(orderId);
    }
}
```

> **💡 Simple Explanation:** JSpecify `@NullMarked` is like putting a *"No empty boxes allowed unless labeled fragile"* rule on an entire warehouse, while `@McpTool` is like putting a clear labeled button on your Spring service so any AI assistant knows exactly what it does and how to press it safely.
>
> **🌍 Real-World Use Case:** Customer-support copilots expose order lookup and refund-status checks via `@McpTool` (enforcing user/tenant authorization inside Java code) while Boot 4 teams eliminate surprise `NullPointerException`s at compile time using `@NullMarked` + NullAway.

---

### Q11. JPA Relationships & Auditing Annotations (`@OneToOne`, `@OneToMany`, `@ManyToMany`, `@JoinColumn`, `@Embedded`, `@Embeddable`, `@EnableJpaAuditing`, `@EntityListeners`, `@CreatedDate`, `@LastModifiedDate`)
**Answer:**

| Annotation | When to Use | Classic Gotcha |
| :--- | :--- | :--- |
| **`@OneToMany(mappedBy, cascade, orphanRemoval)`** | Parent → list of children | Always use `mappedBy` on parent to avoid an extra join table! |
| **`@ManyToMany`** | Many-to-many link table | Avoid `CascadeType.REMOVE` — deleting 1 tag could wipe shared entities! |
| **`@JoinColumn(name = "user_id")`** | Foreign key column owner | Put on the **owning** (`@ManyToOne`) side |
| **`@Embeddable` / `@Embedded`** | Reusable value objects (e.g., `Address`, `Money`) | Flattens columns directly into parent table (zero extra JOIN!) |
| **`@EnableJpaAuditing` + `@EntityListeners(AuditingEntityListener.class)`** | Auto-fill audit timestamps & actor | Add on `@MappedSuperclass` `BaseEntity` |
| **`@CreatedDate` / `@LastModifiedDate`** | Auto-set insert & update timestamps | Use `Instant` (UTC), never `LocalDateTime`! |

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {
    @CreatedDate @Column(updatable = false) private Instant createdAt;
    @LastModifiedDate private Instant updatedAt;
}

@Embeddable
public record Address(String city, String zipCode) {}
```

> **💡 Simple Explanation:** `@Embedded` is like taping an address label right onto the main parcel box instead of shipping a separate box, and JPA auditing (`@CreatedDate`, `@LastModifiedDate`) works like an automatic bank stamp that dates every deposit and edit without you writing it manually.
>
> **🌍 Real-World Use Case:** Compliance-heavy banking and healthcare systems inherit `@CreatedDate` / `@LastModifiedDate` on every entity for audit trails, while checkout orders embed shipping `Address` columns directly inside the `orders` table for faster reads.

---

### Q12. Jackson JSON Annotations (`@JsonProperty`, `@JsonIgnore`, `@JsonInclude`, `@JsonFormat`, `@JsonAlias`, `@JsonNaming`, `@JsonTypeInfo`, `@JsonSubTypes`, `@JsonManagedReference`, `@JsonBackReference`)
**Answer:**

| Annotation | When to Use | Gotcha |
| :--- | :--- | :--- |
| **`@JsonProperty("user_id")`** | Rename JSON key (serialize + deserialize) | Remember Boot 4 / Jackson 3 moved package to `tools.jackson.*` (`com.fasterxml.jackson.annotation.*` still shared) |
| **`@JsonIgnore`** | Hide sensitive fields (`passwordHash`, secrets) | Prefer separate DTOs over exposing entities! |
| **`@JsonInclude(NON_NULL)`** | Omit `null` fields to shrink JSON payloads | Great for patch responses & mobile APIs |
| **`@JsonFormat(pattern = ...)`** | Custom date/time serialization format | Prefer ISO-8601 UTC strings |
| **`@JsonAlias({"phone", "mobile"})`** | Accept multiple legacy input field names | Works during **deserialization only** (zero breaking API changes!) |
| **`@JsonNaming(SnakeCaseStrategy.class)`** | Class-wide `snake_case` mapping | Cleaner than annotating 20 fields |
| **`@JsonTypeInfo` + `@JsonSubTypes`** | Polymorphic JSON (`sealed interface` events!) | Pair with explicit subtypes (never arbitrary class names — RCE risk!) |
| **`@JsonManagedReference` / `@JsonBackReference`** | Break bidirectional parent-child infinite JSON loops | Better yet: return DTO `record`s! |

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
public record PaymentEvent(
    @JsonProperty("tx_id") @JsonAlias("transactionId") String txId,
    @JsonIgnore String internalSecret,
    @JsonFormat(shape = JsonFormat.Shape.STRING) Instant timestamp
) {}
```

> **💡 Simple Explanation:** Jackson annotations act like a customs translator at the API border — `@JsonProperty` renames labels between Java and JSON, `@JsonIgnore` hides private notes inside the suitcase, and `@JsonAlias` understands both old and new nicknames during an upgrade.
>
> **🌍 Real-World Use Case:** Public SaaS APIs use `@JsonAlias` to accept old field names seamlessly while migrating clients, `@JsonInclude(NON_NULL)` to cut mobile bandwidth, and `@JsonTypeInfo` to deserialize polymorphic Kafka events (e.g., `OrderCreated`, `OrderCancelled`).

---

### Q13. Actuator, Micrometer & Observability Annotations (`@Endpoint`, `@ReadOperation`, `@WriteOperation`, `@Timed`, `@Observed`, `@Counted`)
**Answer:**

| Annotation | When to Use | What It Gives You |
| :--- | :--- | :--- |
| **`@Endpoint(id = "cache-stats")`** | Build custom Spring Boot Actuator endpoint | Exposed at `/actuator/cache-stats` (secure it!) |
| **`@ReadOperation` / `@WriteOperation`** | Map HTTP `GET` / `POST` on custom `@Endpoint` | Safe operational inspection & runtime toggles |
| **`@Timed("payment.charge")`** | Micrometer latency timer (p50/p95/p99) | Exports straight to Prometheus / Grafana |
| **`@Observed(name = "order.place")`** | **Both metrics + distributed trace span!** | Micrometer Observation API (OpenTelemetry ready) |
| **`@Counted("order.failed")`** | Count method invocations / failures | Tracks error spikes cleanly |

```java
@Component
@Endpoint(id = "feature-flags")
public class FeatureFlagEndpoint {
    @ReadOperation
    public Map<String, Boolean> flags() { return flagService.snapshot(); }

    @WriteOperation
    public void toggle(String name, boolean enabled) { flagService.set(name, enabled); }
}

@Observed(name = "checkout.process")
public OrderDto processCheckout(CheckoutRequest req) { /* auto-traced + timed */ }
```

> **💡 Simple Explanation:** Think of observability annotations like dashboard gauges in a car — `@Timed` measures how long each trip takes, `@Counted` counts how many times the brake triggers, and `@Observed` records both speed AND GPS route so you can trace exactly where traffic slowed down.
>
> **🌍 Real-World Use Case:** SRE teams put `@Observed` on checkout and payment-gateway calls so Grafana and Jaeger show both p99 latency spikes and the exact slow microservice hop during an outage.

---

### Q14. Resilience, Retry, Batch & Modulith Annotations (`@Retryable`, `@Recover`, `@Backoff`, `@CircuitBreaker`, `@RateLimiter`, `@Bulkhead`, `@StepScope`, `@JobScope`, `@ApplicationModuleListener`, `@NamedInterface`)
**Answer:**

| Annotation | Library | When to Use |
| :--- | :--- | :--- |
| **`@Retryable` + `@Backoff`** | Spring Retry | Retry transient network/503 errors with **exponential backoff + jitter** |
| **`@Recover`** | Spring Retry | Fallback method called after retries are exhausted (same return type!) |
| **`@CircuitBreaker(name = "pay")`** | Resilience4j | Fail fast when downstream is down (prevents cascading outages) |
| **`@RateLimiter` / `@Bulkhead`** | Resilience4j | Cap RPS or max concurrent calls to protect shared resources |
| **`@StepScope` / `@JobScope`** | Spring Batch | Late-bind job parameters (`#{jobParameters['date']}`) per batch run |
| **`@ApplicationModuleListener`** | Spring Modulith | Combines `@Async` + `@TransactionalEventListener(AFTER_COMMIT)` + `REQUIRES_NEW` + persistent outbox! |
| **`@NamedInterface`** | Spring Modulith | Expose approved sub-packages cleanly across module boundaries |

```java
@CircuitBreaker(name = "creditBureau", fallbackMethod = "defaultScore")
@Retryable(retryFor = TransientException.class, maxAttempts = 3,
           backoff = @Backoff(delay = 200, multiplier = 2.0, random = true))
public int fetchCreditScore(String userId) { return bureauClient.score(userId); }

public int defaultScore(String userId, Throwable ex) { return -1; }
```

> **💡 Simple Explanation:** Resilience annotations are like electrical safety gear in your house — `@Retryable` tries flipping a flickering switch a couple of times, `@CircuitBreaker` trips the fuse before wires melt, `@Bulkhead` isolates a bathroom leak so it doesn't flood the kitchen, and `@ApplicationModuleListener` guarantees an event ticket isn't lost even if the power blinks.
>
> **🌍 Real-World Use Case:** Fintech apps wrap external credit-bureau and bank APIs with `@CircuitBreaker` + `@Retryable` (with jitter), and modular monoliths use `@ApplicationModuleListener` to send invoices reliably after order commits.

---

### Q15. Spring MVC & Testing Extras (`@CrossOrigin`, `@CookieValue`, `@ModelAttribute`, `@JsonView`, `@TestConfiguration`, `@ActiveProfiles`, `@Sql`, `@DynamicPropertySource`, `@DirtiesContext`)
**Answer:**

| Annotation | When to Use | Gotcha |
| :--- | :--- | :--- |
| **`@CrossOrigin`** | Enable CORS per controller/method | Prefer global `CorsConfigurationSource` in Spring Security! |
| **`@CookieValue("session")`** | Read HTTP cookies cleanly | Combine with `HttpOnly; Secure; SameSite=Lax` |
| **`@ModelAttribute`** | Bind form/query params into a POJO | Common for server-rendered MVC or multi-filter query DTOs |
| **`@JsonView(Views.Public.class)`** | Return different JSON fields per role/endpoint | Lighter than creating duplicate DTOs for simple views |
| **`@TestConfiguration`** | Add/override beans *only* in tests | Avoid polluting component scan in `src/main` |
| **`@ActiveProfiles("test")`** | Load `application-test.yml` | Keeps test settings isolated from dev/prod |
| **`@Sql("/seed.sql")`** | Load deterministic SQL fixtures per test | Pair with cleanup or transaction rollback |
| **`@DynamicPropertySource`** | Inject **Testcontainers** random host/port at runtime | Essential for real PostgreSQL / Kafka / Redis tests! |
| **`@DirtiesContext`** | Force Spring context rebuild after test | **Kills CI speed!** Avoid unless mutating global static state |

```java
@SpringBootTest
@Testcontainers
@ActiveProfiles("test")
class OrderIntegrationTest {
    @Container static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void registerDb(DynamicPropertyRegistry reg) {
        reg.add("spring.datasource.url", pg::getJdbcUrl);
        reg.add("spring.datasource.username", pg::getUsername);
        reg.add("spring.datasource.password", pg::getPassword);
    }
}
```

> **💡 Simple Explanation:** `@DynamicPropertySource` is like writing down your temporary Airbnb Wi-Fi password automatically on check-in instead of hardcoding your home Wi-Fi, while `@DirtiesContext` is like tearing down and rebuilding the entire kitchen after cooking one omelette (use it only as a last resort!).
>
> **🌍 Real-World Use Case:** Production CI pipelines spin up real PostgreSQL and Kafka containers with Testcontainers + `@DynamicPropertySource`, keeping integration tests fast, realistic, and isolated across parallel developers and GitHub Actions runners.
