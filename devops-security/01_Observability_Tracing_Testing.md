# 01. Observability, Distributed Tracing & Integration Testing

> **Navigation**: [Master Index](../README.md) | [Previous: Spring Cloud Gateway](../spring-ecosystem/07_Spring_Cloud_Gateway_Resilience.md) | [Next: Docker & Kubernetes](02_Cloud_Docker_Kubernetes.md)

---

## 📌 Chapter Overview
This module covers **Distributed Tracing with OpenTelemetry (OTel)**, Micrometer Tracing in Spring Boot 3, structured MDC logging, Prometheus/Grafana metric alerts, and **Integration Testing with Testcontainers**.

---

## 1. Distributed Tracing: OpenTelemetry & Micrometer Tracing

```
+-----------------------------------------------------------------------------------+
|                        DISTRIBUTED TRACE CONTEXT PROPAGATION                      |
+-----------------------------------------------------------------------------------+
|  [ Trace ID: 4bf92f3577b34da6a3ce929d0e0e4736 ] (Shared across entire request)    |
|                                                                                   |
|  1. API Gateway:        [ Span A: Gateway Auth & Routing ] (Span ID: 00f067aa0ba) |
|         |                                                                         |
|         | HTTP Header: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f06...  |
|         v                                                                         |
|  2. Order Service:      [ Span B: Process Order & DB Write ] (Span ID: 5fb3f0a91) |
|         |                                                                         |
|         | Kafka Record Header: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736...|
|         v                                                                         |
|  3. Payment Service:    [ Span C: Payment Authorization ] (Span ID: a2c18d990)    |
+-----------------------------------------------------------------------------------+
```

### Q1. How do you implement Distributed Tracing with MDC Logging in Spring Boot 3?
**Answer:**
In Spring Boot 3, Spring Cloud Sleuth was replaced by **Micrometer Tracing with OpenTelemetry (OTel)**.

```xml
<!-- pom.xml Dependencies -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

#### Logback Pattern (`logback-spring.xml`):
```xml
<property name="LOG_PATTERN"
    value="%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level [TraceId: %X{traceId:-}, SpanId: %X{spanId:-}] %logger{36} - %msg%n"/>
```

> **💡 Simple Explanation:** Distributed tracing is like giving a tracking number to a courier package as it travels through multiple sorting facilities. MDC logging automatically stamps every log message with this tracking number so you can connect the dots when debugging.
>
> **🌍 Real-World Use Case:** When a customer places a food order on Zomato, tracing helps developers instantly find logs across the payment gateway, restaurant service, and delivery dispatch using a single tracking ID.

---

## 2. Integration Testing with Testcontainers & `@ServiceConnection`

### Q2. Why is H2 an anti-pattern for integration tests? How does Testcontainers solve it?
**Answer:**
- **Why H2 Fails**: H2 does not support PostgreSQL/MySQL-specific features (e.g., `JSONB`, CTEs, `FOR UPDATE NOWAIT`, Triggers, Sequence generation, full locking semantics). Tests pass on H2 in CI but fail in production on real databases!
- **Testcontainers Solution**: Spins up real, lightweight Docker containers (PostgreSQL, Kafka, Redis) for the duration of the test.
- **Spring Boot 3.1+ `@ServiceConnection`**: Automatically configures all Spring datasource, Kafka, and Redis connection properties without manual `@DynamicPropertySource` boilerplate!

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class OrderServiceIntegrationTests {

    @Container
    @ServiceConnection // Automatically sets spring.datasource.url/username/password!
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    @ServiceConnection // Automatically sets spring.kafka.bootstrap-servers!
    static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.5.0"));

    @Autowired private OrderRepository orderRepo;
    @Autowired private TestRestTemplate restTemplate;

    @Test
    void shouldCreateOrderAndPersistToRealPostgres() {
        OrderRequest request = new OrderRequest(100L, 50.0);
        ResponseEntity<OrderDto> response = restTemplate.postForEntity("/api/v1/orders", request, OrderDto.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(orderRepo.findById(response.getBody().id())).isPresent();
    }
}
```

---

> **💡 Simple Explanation:** Using a toy database like H2 for tests is like practicing driving in a video game and expecting it to handle real NYC rush-hour traffic. Testcontainers gives you the exact same real car to drive on your test track before hitting the actual road.
>
> **🌍 Real-World Use Case:** An e-commerce app using complex PostgreSQL JSONB features during an Amazon flash sale will crash in production if tested on H2, but Testcontainers ensures you test against a real PostgreSQL instance locally.

> **Next Chapter**: [30 Cloud-Native Deployments: Docker & Kubernetes](02_Cloud_Docker_Kubernetes.md)

