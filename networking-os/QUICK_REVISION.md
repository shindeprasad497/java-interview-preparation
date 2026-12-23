# Networking OS — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **2 guides** in networking-os/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. TCP/IP, HTTP/1.1 → HTTP/2 → HTTP/3 (QUIC) & TLS 1.3 Internals](01_TCP_HTTP3_QUIC_and_TLS13.md)
- [02. Linux Internals for Java Developers](02_Linux_Internals_for_Java_Devs.md)

---

## 01. TCP/IP, HTTP/1.1 → HTTP/2 → HTTP/3 (QUIC) & TLS 1.3 Internals

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How do HTTP/1.1, HTTP/2, and HTTP/3 (QUIC) solve Head-of-Line (HoL) blocking?** | Think of it like a grocery store checkout line. HTTP/1.1 is one person per lane, HTTP/2 is one lane with many people moving together, but if the first person fumbles their wallet, everyone behind them gets stuck. HTTP/3 gives everyone their own express lane, so if one person slows down, nobody else is affected. | This is why your Netflix stream or YouTube video continues to play smoothly even when you move between Wi-Fi and 5G networks, preventing a total stall. |
| **Q2. How does TLS 1.3 speed up HTTPS and defend against quantum decryption?** | TLS 1.3 is like a high-speed express check-in at a hotel where you get your room key in one step instead of two. It also uses super-strong, modern locks that are specifically designed to be impossible to pick even for future supercomputers. | Banking apps use this to ensure that your sensitive financial data remains encrypted and safe, even if someone records your traffic today to try and crack it years later with better technology. |
| **Q3. Why do `TIMEWAIT` sockets pile up during load tests or bursts?** | Think of it like a restaurant table kept empty for a full minute after customers leave, just in case they accidentally dropped their wallet under the chair. If thousands of people leave all at once, the restaurant quickly runs out of empty tables. | During a massive Amazon flash sale, poorly configured microservices opening a brand new HTTP connection for every single click will rapidly exhaust all available local ports, causing sudden connection failures. |

**Senior Gotchas & Tips:**
- **Java 26+ tie-in:** Built-in **HTTP/3 support in `java.net.http.HttpClient` (JEP 517)** gives Java services lower tail latency on lossy mobile/edge networks with zero third-party deps!
- In microservices, **mTLS (Mutual TLS)** authenticates **both client and server** certificates — core Zero-Trust pattern enforced automatically by Istio / Linkerd service meshes.
- Creating a new HTTP client per request also blows away TLS session reuse and burns CPU on repeated handshakes!

## 02. Linux Internals for Java Developers

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does `epoll` enable Netty and Virtual Threads to handle 1M+ connections?** | Imagine a waiter who checks every single table in a restaurant to see if they need help, versus one who only visits the tables that actually raise their hand. epoll is like that smart waiter who only focuses on the tables that are ready to order, allowing them to manage a huge crowded dining room with ease. | This is exactly how Netty and Java Virtual Threads handle millions of simultaneous users on chat apps like WhatsApp or Slack without crashing the system. |
| **Q2. How does Zero-Copy (`sendfile` / `transferTo`) make Kafka and Nginx blazingly fast?** | Instead of a waiter carrying a plate from the kitchen to a staging area and then to the table, Zero-Copy is like the kitchen putting the food directly onto a rolling cart that goes straight to the customer. It skips all the extra hand-offs, making the service much faster and less exhausting for the staff. | Apache Kafka uses this to stream massive amounts of data from disk to your network instantly, which is why your video feeds on Netflix don't buffer even when millions are watching. |
| **Q3. How do Linux cgroups v2 and the OOM Killer affect Java inside Docker/Kubernetes?** | Think of cgroups as a strict bouncer at a club who gives every guest a specific amount of space and kicks them out instantly if they start knocking over furniture. The OOM Killer is that bouncer who forcefully removes a guest the moment they cross the memory limit, giving them no time to even say goodbye. | In Kubernetes, if your Java application uses too much memory, the Linux kernel will instantly terminate the container to protect the rest of the server, often seen as an exit code 137 error. |

**Senior Gotchas & Tips:**
- Check your container's open file limit (`ulimit -n`): even with `epoll`, a default limit of `1024` caps simultaneous sockets/files and throws `Too many open files`!
- That's the secret behind **Apache Kafka** serving gigabytes/sec of consumer reads directly from Linux **Page Cache** without bloating the JVM heap!
- Always set `-XX:MaxRAMPercentage=70.0` + `-XX:MaxDirectMemorySize=...` (leaving ~25–30% off-heap headroom) and configure `-XX:+ExitOnOutOfMemoryError` so K8s restarts cleanly instead of limping in a corrupted state.
