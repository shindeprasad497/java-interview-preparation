# 30. Cloud-Native Deployments: Docker & Kubernetes

> **Navigation**: [Master Index](../README.md) | [Previous: Observability & Testing](29_Observability_Tracing_Testing.md) | [Next: System Design Scenarios](../distributed-systems/31_System_Design_High_Scale_Scenarios.md)

---

## 📌 Chapter Overview
This module covers containerizing Spring Boot applications with **Docker Multi-Stage Builds & LayerTools**, configuring **Kubernetes Liveness / Readiness Probes**, and managing **Graceful Shutdown**.

---

## 1. Multi-Stage Dockerfile with Spring Boot LayerTools

### Q1. Why is single-layer `COPY target/*.jar app.jar` an anti-pattern?
**Answer:**
A fat JAR mixes external dependencies (which rarely change) with application business classes (which change constantly). Copying the whole JAR in one Docker layer forces Docker to re-download the entire 100 MB+ layer on every deployment.

#### Production Solution: Spring Boot LayerTools
Splits the JAR into 4 distinct layers:
1. `dependencies` (Third-party JARs) $\rightarrow$ Cached indefinitely!
2. `spring-boot-loader`
3. `snapshot-dependencies`
4. `application` (Only your compiled `.class` files, ~200 KB) $\rightarrow$ Rebuilt in seconds!

```dockerfile
# Stage 1: Extract layers using Layertools
FROM eclipse-temurin:21-jre-alpine AS builder
WORKDIR /builder
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} application.jar
RUN java -Djarmode=layertools -jar application.jar extract

# Stage 2: Final Minimal Runtime Image
FROM eclipse-temurin:21-jre-alpine
WORKDIR /application

# Run as non-privileged security user
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

# Copy layers ordered from least-frequently to most-frequently changed
COPY --from=builder /builder/dependencies/ ./
COPY --from=builder /builder/spring-boot-loader/ ./
COPY --from=builder /builder/snapshot-dependencies/ ./
COPY --from=builder /builder/application/ ./

EXPOSE 8080
ENTRYPOINT ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=75.0", "org.springframework.boot.loader.launch.JarLauncher"]
```

> **💡 Simple Explanation:** Imagine packing a huge suitcase where you mix heavy winter coats with your daily socks; whenever you change a single sock, you have to repack the entire heavy suitcase. Similarly, bundling giant libraries with tiny code changes forces Docker to re-download the whole massive file every single time.
>
> **🌍 Real-World Use Case:** When deploying a quick bug fix on a Zomato microservice, layering ensures Docker only uploads your tiny changed code file instead of waiting ages to re-download 100 MB of dependencies.

---

## 2. Kubernetes Deployment Manifest with Probes & Graceful Shutdown

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Max pods created above target during deployment
      maxUnavailable: 0  # Zero downtime deployment guarantee
  template:
    spec:
      terminationGracePeriodSeconds: 45 # Give Spring Boot 30s to finish active requests
      containers:
        - name: order-service
          image: registry.example.com/order-service:v1.2.0
          resources:
            requests:
              memory: "1Gi"
              cpu: "500m"
            limits:
              memory: "1.5Gi"
              cpu: "1000m"
          # 1. Startup Probe: Allows slow startup without killing pod prematurely
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            failureThreshold: 30
            periodSeconds: 2
          # 2. Liveness Probe: Restarts pod if deadlocked or JVM frozen
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
          # 3. Readiness Probe: Removes pod from K8s Service load balancer if busy
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
```

#### Graceful Shutdown Configuration (`application.yml`):
```yaml
server:
  shutdown: graceful # Rejects new incoming HTTP requests, finishes active in-flight requests

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

---

### Q2. What is the difference between `startupProbe`, `livenessProbe`, and `readinessProbe` in Kubernetes?
**Answer:**
- **`startupProbe`**: Protects slow-starting JVMs — disables liveness/readiness checks until the app finishes booting.
- **`livenessProbe`**: Checks if the JVM is deadlocked/frozen — **failure restarts the pod**.
- **`readinessProbe`**: Checks if the pod can serve traffic right now (e.g., DB/Kafka reachable) — **failure removes it from Service load balancing** without killing it!

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 5
  failureThreshold: 3
```

> [!TIP]
> **Production Trap**: Never wire external dependencies (like a flaky third-party API or DB restart) into `livenessProbe` — otherwise K8s enters a **cascading restart storm** across every healthy pod!

> **💡 Simple Explanation:** Think of an apartment building manager: startupProbe is waiting for you to wake up and brush your teeth before checking on you, livenessProbe checks if you passed out and need a paramedic (restart), and readinessProbe checks if you are busy on a phone call so visitors shouldn't be sent to your door yet.
>
> **🌍 Real-World Use Case:** In an Amazon flash sale, if a payment pod's database goes down, readinessProbe temporarily stops routing new checkout traffic to it without violently killing and restarting the pod.

---

### Q3. Why do Java containers get `OOMKilled` (exit code 137) even when `-Xmx` is set below the K8s memory limit?
**Answer:**
`-Xmx` limits **only Java Heap**. The JVM also consumes **Metaspace, Thread Stacks (~1 MB × threads), Direct ByteBuffers (Netty/NIO), CodeCache, and native libs**. Always leave **25–30% headroom** above heap inside container memory limits.

```dockerfile
# Safe formula: 70-75% of container limit goes to heap; rest covers Metaspace/stacks/direct mem
ENTRYPOINT ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=70.0", "-XX:MaxDirectMemorySize=256m", "-jar", "app.jar"]
```

> [!TIP]
> On **Java 25+**, add `-XX:+UseCompactObjectHeaders` (default in Java 27) to shrink object headers and cut heap usage by 10–20% inside K8s pods!

> **💡 Simple Explanation:** Setting your grocery bag size limit doesn't account for the heavy backpack, coat, and shoes you are also wearing inside a crowded elevator. Java uses extra memory for threads and system work outside of just its main storage heap.
>
> **🌍 Real-World Use Case:** When running a high-traffic Netflix video streaming service backend in Kubernetes, Netty's direct memory usage combined with heavy thread stacks can unexpectedly breach container limits if you only budgeted for the Java heap.

---

### Q4. How do you achieve true zero-downtime rolling updates in Kubernetes when a pod terminates?
**Answer:**
During `RollingUpdate`, K8s removes the pod IP from kube-proxy/Ingress **asynchronously** in parallel with sending `SIGTERM`. Without a `preStop` sleep, in-flight requests still arrive at the dying pod and return **HTTP 502**!

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 5"] # Wait for load balancer endpoints to drain before SIGTERM!
```

> [!TIP]
> Always ensure `terminationGracePeriodSeconds` > `preStop sleep` + `spring.lifecycle.timeout-per-shutdown-phase` (e.g., `45s` > `5s + 30s`).

---

> **💡 Simple Explanation:** It is like a restaurant waiter who is told their shift is over, but instead of walking out immediately while customers still have food in their mouths, they politely wait five seconds to finish delivering plates before leaving.
>
> **🌍 Real-World Use Case:** During a seamless deployment of a UPI payment gateway update, a brief pause prevents active customer transactions from failing with HTTP 502 errors while old pods shut down.

> **Next Chapter**: [31 System Design: High-Scale Scenarios & Protocols](../distributed-systems/31_System_Design_High_Scale_Scenarios.md)

