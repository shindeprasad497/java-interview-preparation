# 07. Microservices Patterns — Complete End-to-End Deep Dive & Implementation Guide

> **Navigation**: [Distributed Systems Index](README.md) | [Previous: Production Incidents](06_Production_Incident_PostMortems.md) | [Quick Revision](QUICK_REVISION.md) | [Master Index](../README.md)

---

## 📌 Chapter Overview
A **start-to-end architectural and implementation manual** for the most heavily tested **Microservices Patterns**: **API Gateway** (why needed, internal routing lifecycle, predicates/filters, YAML + Java config, key factors), **Saga Pattern** (2PC failure, Choreography vs. Orchestration state machine, pivot/compensatable/retriable steps, semantic locks), **Circuit Breaker & Resilience4j** (state machine, sliding windows, retry ordering, bulkheads), **Service Discovery & Load Balancing**, **BFF / API Composition**, **Sidecar / Service Mesh**, and **Database-per-Service**.

---

### Q1. API Gateway — Why is it needed, how does it route internally, and how do you implement it end-to-end?
**Answer:**

#### 1. Why Do We Need an API Gateway? (Without vs. With)
Without a Gateway, mobile/web clients must know **dozens of internal service URLs**, handle **cross-cutting auth/rate-limiting** inconsistently in every microservice, suffer **chatty round trips** over cellular networks, and expose internal topology to attackers.

An API Gateway provides a **single entry point** solving 7 concerns in one place:
1. **TLS Termination & Edge Security:** Decrypts HTTPS once at the edge; validates JWT/OAuth2 before bad traffic touches internal pods.
2. **Dynamic Routing & Path Rewriting:** Maps `/api/orders/**` → `order-service` and `/api/users/**` → `user-service`.
3. **Rate Limiting & Quota Enforcement:** Redis Token Bucket per IP / API key / Tenant ID.
4. **Protocol Translation:** Exposes REST/JSON externally while calling **gRPC** or internal HTTP services downstream.
5. **Canary / Weighted Routing:** Splits `95%` traffic to `v1` and `5%` to `v2` safely.
6. **Centralized Observability:** Injects `X-Correlation-Id` / OpenTelemetry trace headers on every request before forwarding.
7. **Zero-Downtime Strangler Migration:** Routes migrated endpoints to new microservices while proxying legacy endpoints to the monolith.

#### 2. How Routing Works Internally (Spring Cloud Gateway Lifecycle)
Spring Cloud Gateway runs on **Project Reactor + Netty (non-blocking event loop)** — **never** Spring MVC/Tomcat!
```
Client HTTP Request
   │
   ▼
[ Netty HttpServer ]
   │
   ▼
[ Gateway Handler Mapping (RoutePredicateHandlerMapping) ]
   │  Tests Route Predicates in order:
   │  Path=/api/v1/orders/** AND Method=GET,POST AND Header=X-Api-Version
   ▼
[ FilteringWebHandler ]
   │  Runs Pre-Filters (sorted by Ordered):
   │   1. JwtAuthGlobalFilter (-100)  -> verify JWT, inject X-User-Id
   │   2. RedisRateLimiter (-50)       -> check token bucket
   │   3. StripPrefix / RewritePath    -> /api/v1/orders/42 -> /orders/42
   │   4. CircuitBreakerFilter         -> wrap downstream call
   ▼
[ NettyRoutingFilter ]
   │  Resolves `lb://order-service` via LoadBalancerClient + Discovery (Eureka/K8s)
   │  Picks healthy instance (Round-Robin / Least-Loaded) & opens async Netty call
   ▼
[ Downstream Microservice Response ]
   │  Runs Post-Filters (add response headers, log latency/status)
   ▼
Client HTTP Response
```

#### 3. Complete Implementation (YAML Routes + Canary Split + Java Global Filter)
```yaml
spring:
  cloud:
    gateway:
      httpclient:
        connect-timeout: 1000        # Never wait forever on dead pods!
        response-timeout: 5s         # Hard downstream read timeout
      routes:
        # 1. Standard Route with StripPrefix + Rate Limiter + Circuit Breaker
        - id: order-service-route
          uri: lb://order-service    # 'lb://' = client-side load balancing via Service Discovery
          predicates:
            - Path=/api/v1/orders/**
            - Method=GET,POST,PUT
          filters:
            - StripPrefix=2          # Drops '/api/v1' -> forwards '/orders/**'
            - AddRequestHeader=X-Gateway-Source, public-edge
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
                key-resolver: "#{@userKeyResolver}"
            - name: CircuitBreaker
              args:
                name: orderServiceCB
                fallbackUri: forward:/fallback/orders

        # 2. Canary Weighted Routing (90% v1, 10% v2)
        - id: checkout-v1
          uri: lb://checkout-v1
          predicates:
            - Path=/api/v1/checkout/**
            - Weight=checkout-group, 90
        - id: checkout-v2
          uri: lb://checkout-v2
          predicates:
            - Path=/api/v1/checkout/**
            - Weight=checkout-group, 10
```

```java
@Bean
public KeyResolver userKeyResolver() {
    // Rate-limit per authenticated user, fallback to client IP
    return exchange -> Mono.justOrEmpty(exchange.getRequest().getHeaders().getFirst("X-User-Id"))
        .switchIfEmpty(Mono.just(
            Objects.requireNonNull(exchange.getRequest().getRemoteAddress()).getAddress().getHostAddress()
        ));
}
```

#### 4. Key Design Factors & Anti-Patterns
- **Never put business logic or DB queries in the Gateway!** Blocking JDBC calls inside Netty's tiny event-loop threads freezes the entire gateway!
- **Always run multiple Gateway replicas** behind a cloud L7/L4 Load Balancer (the Gateway itself must not become a Single Point of Failure).
- **Propagate timeouts & trace IDs:** Gateway timeout must be slightly *larger* than downstream service timeout, and every request gets a `traceparent` / `X-Request-Id`.

> **💡 Simple Explanation:** Think of an API Gateway like an airport security & check-in terminal — passengers don't walk straight onto random runways; everyone enters one gate where passports (JWT) are checked, bags (rate limits) are weighed, and signs route each person to the exact right boarding gate.
>
> **🌍 Real-World Use Case:** Netflix (Zuul/Spring Cloud Gateway) and Uber route billions of mobile requests through edge gateways that validate tokens, throttle abusive scrapers, and shift 5% canary traffic to new releases without updating mobile apps.

---

### Q2. Saga Pattern — Why does 2PC fail, and how do you implement Saga Orchestration & Choreography end-to-end?
**Answer:**

#### 1. Why Traditional ACID / 2PC Fails in Microservices
In a monolith, `@Transactional` locks rows inside one database. Across 3 microservices (`Order DB`, `Payment DB`, `Inventory DB`), **Two-Phase Commit (2PC / XA)** holds locks across network calls while a coordinator polls *"Prepare?" → "Commit!"*:
- If **1 service or network link stalls**, **all 3 databases stay locked**, destroying throughput and availability!
- Modern brokers (Kafka) and NoSQL DBs (DynamoDB/Redis) don't even support XA 2PC.

#### 2. How the Saga Pattern Works (3 Transaction Types)
A **Saga** breaks one distributed transaction into a sequence of **local ACID transactions** $T_1, T_2, \dots, T_n$. If $T_k$ fails, the Saga executes **compensating transactions** $C_{k-1} \dots C_1$ in reverse order to semantically undo earlier steps!

Every step in a Saga falls into one of 3 categories:
1. **Compensatable Transactions ($T_1 \dots T_{p-1}$):** Can be undone later (e.g., `createOrder(PENDING)`, `reserveInventory()`, `authorizePayment()`).
2. **Pivot Transaction ($T_p$):** The **point of no return** (e.g., `capturePayment()`). Once it succeeds, the Saga commits to finishing forward!
3. **Retriable Transactions ($T_{p+1} \dots T_n$):** Guaranteed to succeed eventually via retries (e.g., `createShipment()`, `sendConfirmationEmail()`).

#### 3. Approach A: Saga Orchestration (End-to-End State Machine Implementation)
A central **Orchestrator** owns a persistent **`saga_state` table** and sends explicit commands (`ReserveStock`, `ChargeCard`, `RefundCard`).

```
[OrderController] -> POST /orders
        │
        ▼ (Saves Order=PENDING + Saga=STARTED in local DB)
[ OrderSagaOrchestrator ]
   ├── Step 1: Call/Send ReservePayment  ──(FAIL)──► Mark Order=CANCELLED (Done)
   │        │ (SUCCESS)
   ├── Step 2: Call/Send ReserveStock    ──(FAIL)──► Run C1: RefundPayment -> Order=CANCELLED
   │        │ (SUCCESS - Pivot!)
   └── Step 3: Mark Order=CONFIRMED + Outbox Event(OrderConfirmed) -> Retriable Shipping!
```

```java
public enum SagaStep { STARTED, PAYMENT_RESERVED, INVENTORY_RESERVED, COMPLETED, COMPENSATING, FAILED }

@Entity
@Table(name = "order_sagas")
public class OrderSagaState {
    @Id private UUID sagaId;
    private UUID orderId;
    @Enumerated(EnumType.STRING) private SagaStep step;
    @Version private Long version; // Optimistic lock prevents concurrent double-step execution!
}

@Service
public class OrderSagaOrchestrator {
    private final OrderSagaRepo sagaRepo;
    private final PaymentClient paymentClient;
    private final InventoryClient inventoryClient;

    public void executeOrderSaga(OrderRequest req) {
        OrderSagaState saga = sagaRepo.save(OrderSagaState.start(req.orderId()));

        // Step 1: Reserve Payment (Compensatable)
        boolean paid = paymentClient.reserve(req.orderId(), req.amount(), /*idempotencyKey=*/ saga.getSagaId());
        if (!paid) {
            transition(saga, SagaStep.FAILED);
            return;
        }
        transition(saga, SagaStep.PAYMENT_RESERVED);

        // Step 2: Reserve Inventory
        boolean reserved = inventoryClient.reserve(req.orderId(), req.items(), saga.getSagaId());
        if (!reserved) {
            transition(saga, SagaStep.COMPENSATING);
            // Compensate Step 1 with exact same idempotencyKey!
            paymentClient.refund(req.orderId(), saga.getSagaId());
            transition(saga, SagaStep.FAILED);
            return;
        }

        // Step 3: Pivot succeeded -> Confirm order
        transition(saga, SagaStep.COMPLETED);
    }

    @Transactional
    protected void transition(OrderSagaState saga, SagaStep next) {
        saga.setStep(next);
        sagaRepo.save(saga);
    }
}
```

#### 4. Approach B: Saga Choreography (Event-Driven)
- `OrderService` saves `Order(PENDING)` + Outbox → Kafka `order-created`.
- `PaymentService` consumes `order-created` → charges card → publishes `payment-succeeded` or `payment-failed`.
- `InventoryService` consumes `payment-succeeded` → reserves stock → publishes `stock-reserved` or `stock-failed` (which `PaymentService` listens to in order to issue a refund!).

#### 5. Critical Minor Details Interviewers Ask About Sagas
- **Lack of Isolation (Dirty Reads / Lost Updates):** Because $T_1$ commits immediately before $T_2$ runs, another user could see an unconfirmed order! **Fix: Semantic Lock** — mark the row `status = PENDING_APPROVAL` during the Saga, and clear it only on `COMPLETED` or `FAILED`.
- **Idempotency is Mandatory:** Network retries can deliver `RefundPayment` twice — every Saga command/event must carry a `sagaId` / `idempotencyKey` checked in a unique DB table!
- **Forward Recovery vs. Backward Recovery:** Steps *before* the Pivot roll back (backward); steps *after* the Pivot retry until success (forward).

> **💡 Simple Explanation:** Think of booking a vacation trip — you book a refundable flight, then a refundable hotel, then non-refundable concert tickets. If the hotel is sold out, you don't freeze all airlines in the world (2PC); you simply cancel the flight you just booked (compensating transaction)!
>
> **🌍 Real-World Use Case:** Uber Eats / Swiggy order placement uses Saga Orchestration with `PENDING` semantic locks and idempotency keys across Payment, Restaurant Acceptance, and Delivery Partner assignment.

---

### Q3. Circuit Breaker, Bulkhead, Retry & Timeout — Why cascading failures happen and how Resilience4j prevents them?
**Answer:**

#### 1. Why Is a Circuit Breaker Needed?
Imagine `OrderService` has 200 Tomcat threads and calls `InventoryService`, which hangs for 30s because its DB is slow:
- Without a Circuit Breaker, **all 200 threads pile up waiting 30s** → `OrderService` crashes → `APIGateway` waits on `OrderService` and **collapses too** (Cascading Failure across the entire company!).
- A **Circuit Breaker** detects the spike, **trips `OPEN`**, and **fails fast in 1ms** (or returns a cached fallback), protecting both `OrderService` threads and giving `InventoryService` breathing room to recover!

#### 2. Circuit Breaker State Machine (Exact Transitions)
```
                   failureRate >= 50% OR slowCallRate >= 80%
   [ CLOSED ] ──────────────────────────────────────────────────► [ OPEN ]
       ▲                                                              │
       │                                              waitDuration (e.g. 10s)
       │   trial calls pass (< threshold)                             ▼
       └────────────────────────── [ HALF_OPEN ] ◄────────────────────┘
                                         │
                        trial calls fail └─► back to [ OPEN ]
```

#### 3. Minor Details Interviewers Love
- **Count-Based vs. Time-Based Sliding Window:**
  - `COUNT_BASED` (e.g., last 20 calls): waits until `minimumNumberOfCalls` (e.g., 10) before tripping.
  - `TIME_BASED` (e.g., last 30 seconds): ideal for variable/bursty traffic.
- **`slowCallRateThreshold`:** Trips even when calls return `200 OK`, if they take longer than `slowCallDurationThreshold` (e.g., > 2s) — stops silent latency exhaustion!
- **Aspect Execution Order (CRITICAL!):** By default in Resilience4j:
  `Retry (CircuitBreaker (RateLimiter (TimeLimiter (Bulkhead (Function)))))`
  Wait — why does `Retry` wrap `CircuitBreaker`? Because each retry hits the `CircuitBreaker` and counts toward failure metrics — if the circuit trips `OPEN`, retries stop hammering the dead service immediately!
- **Bulkhead (Isolate Blast Radius):**
  - `SEMAPHORE` bulkhead (`maxConcurrentCalls: 25`): lightweight counter, zero extra threads — best for **Virtual Threads / reactive**!
  - `THREADPOOL` bulkhead: bounded separate queue + thread pool — best for legacy blocking platform threads.

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryCB:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20
        minimumNumberOfCalls: 10
        failureRateThreshold: 50
        slowCallRateThreshold: 70
        slowCallDurationThreshold: 2s
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 4
        recordExceptions: [java.io.IOException, java.util.concurrent.TimeoutException]
        ignoreExceptions: [com.example.InvalidOrderException] # Never trip on 4xx client bugs!
  retry:
    instances:
      inventoryCB:
        maxAttempts: 3
        waitDuration: 200ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true   # Jitter prevents thundering-herd retry storms!
```

> **💡 Simple Explanation:** A Circuit Breaker works just like the electrical trip switch in your home — if an appliance short-circuits, the breaker snaps `OPEN` in milliseconds so your whole house doesn't catch fire, and tests one brief reset later (`HALF_OPEN`) before restoring full power.
>
> **🌍 Real-World Use Case:** On an e-commerce product page, if the Recommendations service goes down, the Circuit Breaker trips `OPEN` and falls back to popular cached items in 1ms so users can still add products to cart and pay!

---

### Q4. Service Discovery & Client-Side Load Balancing — How does `lb://order-service` actually resolve IPs?
**Answer:**
Microservice pods spin up and die dynamically in Kubernetes/AWS Auto-Scaling with ephemeral IPs — hardcoding URLs breaks immediately.

#### Two Discovery Models:
1. **Client-Side Discovery (Eureka / Consul + Spring Cloud LoadBalancer):**
   - Each pod registers its `IP:port` and sends a **heartbeat every 30s**.
   - Clients fetch & cache the registry locally (3 cache layers in Eureka: `registry` → `readOnlyCacheMap` → `readWriteCacheMap`, refreshed every ~30s) and pick an instance locally (`lb://order-service`).
   - **Self-Preservation Mode:** If >15% of heartbeats suddenly vanish (network blip between Eureka and pods), Eureka **freezes evictions** instead of deleting every healthy service!
2. **Server-Side Discovery (Kubernetes Service / Envoy / AWS ALB):**
   - App simply calls `http://order-service:8080` — Kubernetes `kube-proxy` / CoreDNS / Envoy routes to healthy `Ready` pods automatically (zero Eureka server needed!).

> **💡 Simple Explanation:** Service Discovery is like a live hotel reception desk — rooms (pods) check in when they open, ring the desk every 30 seconds to prove they're still alive, and guests (`lb://order-service`) ask the desk which room is open right now instead of memorizing old room numbers.
>
> **🌍 Real-World Use Case:** Spring Cloud apps on VMs use Eureka/Consul for `lb://` routing, while Kubernetes-native apps rely on K8s Services + `readinessProbe` (or Envoy) for automatic endpoint updates during rolling deployments.

---

### Q5. Backend-for-Frontend (BFF) & API Composition Pattern
**Answer:**
- **Problem:** A mobile app needs a compact 4-field JSON payload in **1 HTTP call**, while a desktop admin portal needs 30 columns and charts — a single generic REST API causes either **over-fetching** or **5 sequential client calls**.
- **Solution (API Composition / BFF):** Create thin channel-specific BFFs (`MobileBFF`, `WebBFF`) that fan out in parallel to `OrderService`, `UserService`, and `TrackingService` using **Java 25 `StructuredTaskScope`** (or `CompletableFuture`), merge results, and **gracefully degrade** non-critical failures (e.g., return order even if `TrackingService` times out!).

```java
public DashboardResponse loadOrderDashboard(String orderId) throws InterruptedException {
    try (var scope = StructuredTaskScope.open(
            StructuredTaskScope.Joiner.awaitAll(),
            cf -> cf.withTimeout(Duration.ofMillis(800)))) {

        var orderTask = scope.fork(() -> orderClient.getOrder(orderId));
        var trackingTask = scope.fork(() -> trackingClient.getEta(orderId));
        scope.join();

        OrderDto order = orderTask.get(); // Critical: must succeed
        String eta = trackingTask.state() == Subtask.State.SUCCESS ? trackingTask.get() : "ETA unavailable";
        return new DashboardResponse(order, eta);
    }
}
```

> **💡 Simple Explanation:** A BFF is like a personal waiter who runs to the main kitchen, the dessert counter, and the drink bar at the same time and brings everything back on one neat tray tailored to your table.
>
> **🌍 Real-World Use Case:** Food delivery apps (Swiggy/Uber Eats) use a Mobile BFF to fetch restaurant info, live ETA, and active coupons in parallel, gracefully hiding promo banners if the coupon service is slow.

---

### Q6. Sidecar & Service Mesh (Envoy / Istio) — When do you move networking out of Java?
**Answer:**
In polyglot microservice fleets (Java + Go + Python + Node), implementing **mTLS rotation, retries, circuit breaking, canary traffic splitting, and distributed tracing** inside every language's library creates huge maintenance drift.

- **Sidecar Pattern:** Deploy an ultra-fast **Envoy proxy container** right beside every app container in the same Kubernetes Pod.
- `iptables` / eBPF transparently intercepts all inbound/outbound pod traffic through Envoy — your Spring Boot app just sends plain HTTP on localhost, while Envoy handles **Zero-Trust mTLS, retries, timeouts, and OpenTelemetry spans** automatically!
- **Key Trade-off (When NOT to use it):** Adds ~2–5ms hop latency, extra RAM/CPU per pod, and steep YAML ops complexity — overkill for < 10 homogeneous Spring Boot services!

> **💡 Simple Explanation:** A Sidecar is like giving every delivery driver a smart co-pilot who handles tolls, security passes (mTLS), GPS rerouting (retries), and trip logs automatically while the driver focuses purely on driving.
>
> **🌍 Real-World Use Case:** Large multi-language enterprises (Lyft, Airbnb, banks) run Istio + Envoy sidecars to enforce company-wide Zero-Trust mTLS without touching a single line of application code.

---

### Q7. Database-per-Service, Strangler Fig & Anti-Corruption Layer (ACL)
**Answer:**
1. **Database-per-Service:** Every microservice owns its private schema/DB — **never** let `BillingService` run `SELECT * FROM orders` directly! Otherwise schema changes break other teams and turn microservices into a **Distributed Monolith**. Cross-service data flows strictly via **APIs** or **Kafka events (CQRS local read replica)**.
2. **Strangler Fig:** Put an API Gateway in front of the monolith, extract 1 bounded context (`OrderService`), shift traffic incrementally (`10% → 50% → 100%`), and retire legacy code safely.
3. **Anti-Corruption Layer (ACL):** A translation adapter sitting between a clean new microservice and a messy legacy monolith so legacy column names (`ORD_STAT_CD_99`) never leak into your new domain model.

> **💡 Simple Explanation:** Database-per-Service means every team keeps its own private notebook instead of everyone scribbling over the same shared whiteboard; Strangler Fig is replacing an old bridge one lane at a time without stopping traffic; and an ACL is a translator ensuring old slang doesn't sneak into your new handbook.
>
> **🌍 Real-World Use Case:** Banks modernizing 20-year-old COBOL/Java monoliths use an API Gateway + ACL + Debezium CDC to carve out UPI and card-processing microservices safely with zero downtime.
