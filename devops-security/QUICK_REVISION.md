# Devops Security — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **4 guides** in devops-security/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. Observability, Distributed Tracing & Integration Testing](01_Observability_Tracing_Testing.md)
- [02. Cloud-Native Deployments: Docker & Kubernetes](02_Cloud_Docker_Kubernetes.md)
- [03. Enterprise Security, OWASP Top 10 for Java & Zero-Trust](03_Enterprise_Security_OWASP_Java.md)
- [04. Build Tools, Maven POM Anatomy, Multi-Module Projects & DevOps](04_Build_Tools_CI_CD_DevOps.md)

---

## 01. Observability, Distributed Tracing & Integration Testing

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How do you implement Distributed Tracing with MDC Logging in Spring Boot 3?** | Distributed tracing is like giving a tracking number to a courier package as it travels through multiple sorting facilities. MDC logging automatically stamps every log message with this tracking number so you can connect the dots when debugging. | When a customer places a food order on Zomato, tracing helps developers instantly find logs across the payment gateway, restaurant service, and delivery dispatch using a single tracking ID. |
| **Q2. Why is H2 an anti-pattern for integration tests? How does Testcontainers solve it?** | Using a toy database like H2 for tests is like practicing driving in a video game and expecting it to handle real NYC rush-hour traffic. Testcontainers gives you the exact same real car to drive on your test track before hitting the actual road. | An e-commerce app using complex PostgreSQL JSONB features during an Amazon flash sale will crash in production if tested on H2, but Testcontainers ensures you test against a real PostgreSQL instance locally. |

## 02. Cloud-Native Deployments: Docker & Kubernetes

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Why is single-layer `COPY target/.jar app.jar` an anti-pattern?** | Imagine packing a huge suitcase where you mix heavy winter coats with your daily socks; whenever you change a single sock, you have to repack the entire heavy suitcase. Similarly, bundling giant libraries with tiny code changes forces Docker to re-download the whole massive file every single time. | When deploying a quick bug fix on a Zomato microservice, layering ensures Docker only uploads your tiny changed code file instead of waiting ages to re-download 100 MB of dependencies. |
| **Q2. What is the difference between `startupProbe`, `livenessProbe`, and `readinessProbe` in Kubernetes?** | Think of an apartment building manager: startupProbe is waiting for you to wake up and brush your teeth before checking on you, livenessProbe checks if you passed out and need a paramedic (restart), and readinessProbe checks if you are busy on a phone call so visitors shouldn't be sent to your door yet. | In an Amazon flash sale, if a payment pod's database goes down, readinessProbe temporarily stops routing new checkout traffic to it without violently killing and restarting the pod. |
| **Q3. Why do Java containers get `OOMKilled` (exit code 137) even when `-Xmx` is set below the K8s memory limit?** | Setting your grocery bag size limit doesn't account for the heavy backpack, coat, and shoes you are also wearing inside a crowded elevator. Java uses extra memory for threads and system work outside of just its main storage heap. | When running a high-traffic Netflix video streaming service backend in Kubernetes, Netty's direct memory usage combined with heavy thread stacks can unexpectedly breach container limits if you only budgeted for the Java heap. |
| **Q4. How do you achieve true zero-downtime rolling updates in Kubernetes when a pod terminates?** | It is like a restaurant waiter who is told their shift is over, but instead of walking out immediately while customers still have food in their mouths, they politely wait five seconds to finish delivering plates before leaving. | During a seamless deployment of a UPI payment gateway update, a brief pause prevents active customer transactions from failing with HTTP 502 errors while old pods shut down. |

**Senior Gotchas & Tips:**
- **Production Trap**: Never wire external dependencies (like a flaky third-party API or DB restart) into `livenessProbe` — otherwise K8s enters a **cascading restart storm** across every healthy pod!
- On **Java 25+**, add `-XX:+UseCompactObjectHeaders` (default in Java 27) to shrink object headers and cut heap usage by 10–20% inside K8s pods!
- Always ensure `terminationGracePeriodSeconds` > `preStop sleep` + `spring.lifecycle.timeout-per-shutdown-phase` (e.g., `45s` > `5s + 30s`).

## 03. Enterprise Security, OWASP Top 10 for Java & Zero-Trust

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does SQL Injection occur in Java, and how do you prevent it across JDBC, JPQL, and dynamic `ORDER BY` clauses?** | Imagine a movie ticket counter where the clerk blindly trusts whatever handwritten name you slide under the glass. Using PreparedStatements is like having a strict digital form where names are just treated as text, not extra instructions to steal tickets. | In a banking app, an attacker could exploit raw string queries to bypass login screens and view other users' account balances. |
| **Q2. Deep Dive: Why is Insecure Deserialization dangerous in Java & Jackson?** | This is like accepting an unmarked mystery box from a stranger in the mail and immediately opening it in your living room, only to find it contains a ticking surprise. Whitelisting classes ensures you only unpack trusted items. | On an e-commerce platform like Amazon, malicious JSON payloads sent during checkout could trick Jackson into running harmful system commands. |
| **Q3. What is Server-Side Request Forgery (SSRF) and how do you prevent it in Java?** | Imagine tricking a restaurant delivery person into walking into the manager's private office to fetch supplies instead of going to the public street. Restricting URLs and IP ranges ensures your server only talks to safe, public places. | An attacker uses a webhook feature in Slack or a profile picture fetcher in a social app to secretly query internal cloud metadata servers and steal API keys. |
| **Q4. How do you manage secrets securely in Spring Boot without hardcoding?** | Hardcoding passwords in code is like writing your house keys on the front door mat for anyone to grab. Secret managers and environment variables act like a secure bank vault, handing out keys only when the application officially wakes up. | A payment gateway application fetching database passwords from AWS Secrets Manager at startup instead of keeping them plain text in application.properties. |

## 04. Build Tools, Maven POM Anatomy, Multi-Module Projects & DevOps

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. What is the difference between `<dependencyManagement>` and `<dependencies>`?** | Think of dependencyManagement like a restaurant's approved master grocery list that decides standard brand prices, while dependencies is the actual cart of vegetables you bring into your kitchen to cook today. | In a multi-module banking application built with Maven, the parent POM uses dependencyManagement to freeze the exact Spring Boot version for all teams, while individual service modules use dependencies to pull in what they specifically need. |
| **Q2. How do you configure Root Parent and Child POMs in a Multi-Module Project?** | Imagine an apartment building where the head landlord keeps the master blueprint and utility rules in the main office, while each individual apartment sub-unit handles its own rooms based on those rules. | An enterprise e-commerce platform uses a root parent POM to enforce Java 21 and Spring Boot 3.3 across all sub-projects like order-service and payment-gateway without repeating configuration. |
| **Q3. How do you resolve Maven diamond dependency conflicts in enterprise projects?** | This is like two friends bringing conflicting brand-name adapters to a party; you have to inspect the box to find the mismatch and explicitly tell everyone to use just one standard brand. | When an enterprise app pulls in two different logging library versions via transitive dependencies, developers use mvn dependency:tree to diagnose the clash and add an exclusion tag in their POM. |
| **Q4. Compare Blue-Green vs. Canary Deployments.** | Blue-Green deployment is like having two identical checkout counters where you instantly flip customers to the shiny new counter, whereas Canary is like feeding a new recipe to just 5 percent of your cafe customers first to check for food poisoning. | A food delivery app like Zomato uses Canary deployments to roll out a new payment algorithm to 5% of users first, rolling it back instantly if error rates spike. |
| **Q5. How do Feature Toggles (Togglz / LaunchDarkly) enable continuous delivery?** | Feature toggles are like dimmer switches installed behind a wall; you can wire up the new lights while building the house, but keep them turned completely off until the big opening night. | Streaming platforms like Netflix merge new recommendation engine code straight into production hidden behind a feature flag, safely flipping the switch on for beta testers without redeploying the app. |
