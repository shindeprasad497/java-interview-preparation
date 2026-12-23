# 02. Linux Internals for Java Developers

> **Navigation**: [Networking & OS Index](README.md) | [Previous: TCP, HTTP/3 & TLS 1.3](01_TCP_HTTP3_QUIC_and_TLS13.md)

---

### Q1. How does `epoll` enable Netty and Virtual Threads to handle 1M+ connections?
**Answer:**
Legacy `select()` / `poll()` scan **every single file descriptor** ($O(N)$) on every wake-up — collapsing at ~10k connections!
**`epoll` (Linux kernel)** registers sockets once in a kernel RB-tree and returns **only the ready sockets** ($O(1)$ per active event!) — powering Netty `EventLoop`, Nginx, Node.js, and Java's NIO / Virtual Thread poller!

> [!TIP]
> Check your container's open file limit (`ulimit -n`): even with `epoll`, a default limit of `1024` caps simultaneous sockets/files and throws `Too many open files`!

---

### Q2. How does Zero-Copy (`sendfile` / `transferTo`) make Kafka and Nginx blazingly fast?
**Answer:**
- **Standard `read()` + `write()`:** **4 copies** (Disk → Kernel Page Cache → User JVM Heap → Kernel Socket Buffer → NIC) + **4 context switches** + heavy GC pressure!
- **Zero-Copy (`sendfile` / Java `FileChannel.transferTo()`):** Data flows **Disk → Kernel Page Cache → NIC directly via DMA** — **zero copies into JVM heap**, zero GC garbage!

> [!TIP]
> That's the secret behind **Apache Kafka** serving gigabytes/sec of consumer reads directly from Linux **Page Cache** without bloating the JVM heap!

---

### Q3. How do Linux cgroups v2 and the OOM Killer affect Java inside Docker/Kubernetes?
**Answer:**
- **cgroups v2:** Enforces container **CPU quotas** (throttling) and **memory hard limits**. Modern Java (`-XX:+UseContainerSupport`, default since Java 11+) reads cgroups v2 limits automatically instead of host RAM/cores!
- **Linux OOM Killer (`SIGKILL`, exit code `137`):** When total RSS (Heap + Metaspace + Direct Buffers + Stacks + native libs) exceeds the K8s memory limit, the kernel **kills the container instantly** with zero Java heap dump or `finally` block execution!

> [!TIP]
> Always set `-XX:MaxRAMPercentage=70.0` + `-XX:MaxDirectMemorySize=...` (leaving ~25–30% off-heap headroom) and configure `-XX:+ExitOnOutOfMemoryError` so K8s restarts cleanly instead of limping in a corrupted state.
