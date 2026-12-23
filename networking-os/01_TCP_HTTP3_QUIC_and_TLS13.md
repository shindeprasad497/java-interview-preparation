# 01. TCP/IP, HTTP/1.1 → HTTP/2 → HTTP/3 (QUIC) & TLS 1.3 Internals

> **Navigation**: [Networking & OS Index](README.md) | [Master Index](../README.md) | [Next: Linux Internals](02_Linux_Internals_for_Java_Devs.md)

---

### Q1. How do HTTP/1.1, HTTP/2, and HTTP/3 (QUIC) solve Head-of-Line (HoL) blocking?
**Answer:**

| Version | Transport | Multiplexing | Head-of-Line Blocking |
| :--- | :--- | :--- | :--- |
| **HTTP/1.1** | TCP | 1 active req/conn (needs 6+ sockets) | **Application + TCP HoL** |
| **HTTP/2** | TCP | Many streams over 1 TCP socket | App HoL fixed; **1 lost packet still stalls ALL streams (TCP HoL)!** |
| **HTTP/3** | **UDP (QUIC)** | Independent encrypted streams | **Both fixed!** Plus connection migration (Wi-Fi → 5G)! |

> [!TIP]
> **Java 26+ tie-in:** Built-in **HTTP/3 support in `java.net.http.HttpClient` (JEP 517)** gives Java services lower tail latency on lossy mobile/edge networks with zero third-party deps!

> **💡 Simple Explanation:** Think of it like a grocery store checkout line. HTTP/1.1 is one person per lane, HTTP/2 is one lane with many people moving together, but if the first person fumbles their wallet, everyone behind them gets stuck. HTTP/3 gives everyone their own express lane, so if one person slows down, nobody else is affected.
>
> **🌍 Real-World Use Case:** This is why your Netflix stream or YouTube video continues to play smoothly even when you move between Wi-Fi and 5G networks, preventing a total stall.

---

### Q2. How does TLS 1.3 speed up HTTPS and defend against quantum decryption?
**Answer:**
- **1-RTT Handshake** (down from 2-RTT in TLS 1.2) — removes obsolete/weak ciphers (RSA key exchange, SHA-1, CBC).
- **Forward Secrecy (ECDHE):** Compromising a server's private key today cannot decrypt past recorded traffic.
- **0-RTT Resumption:** Fast repeat connections (watch out: **not replay-safe** — never allow on non-idempotent `POST /pay`!).
- **Post-Quantum Hybrid Key Exchange (ML-KEM — Java 27 JEP 527):** Combines classical ECDHE + lattice-based ML-KEM to defeat *"harvest now, decrypt later"* attacks.

> [!TIP]
> In microservices, **mTLS (Mutual TLS)** authenticates **both client and server** certificates — core Zero-Trust pattern enforced automatically by Istio / Linkerd service meshes.

> **💡 Simple Explanation:** TLS 1.3 is like a high-speed express check-in at a hotel where you get your room key in one step instead of two. It also uses super-strong, modern locks that are specifically designed to be impossible to pick even for future supercomputers.
>
> **🌍 Real-World Use Case:** Banking apps use this to ensure that your sensitive financial data remains encrypted and safe, even if someone records your traffic today to try and crack it years later with better technology.

---

### Q3. Why do `TIME_WAIT` sockets pile up during load tests or bursts?
**Answer:**
When a TCP connection closes, the side that initiated the active `FIN` holds the socket in **`TIME_WAIT`** for `2 × MSL` (typically 60s) to catch stray delayed packets from old sessions.
- **Symptom:** Ephemeral port exhaustion (`Cannot assign requested address`) when opening a new TCP socket for every HTTP request!
- **Fix:** **Always reuse persistent HTTP connection pools** (`keep-alive`) — never construct a new `HttpClient`/`RestClient` per request!

> [!TIP]
> Creating a new HTTP client per request also blows away TLS session reuse and burns CPU on repeated handshakes!

> **💡 Simple Explanation:** Think of it like a restaurant table kept empty for a full minute after customers leave, just in case they accidentally dropped their wallet under the chair. If thousands of people leave all at once, the restaurant quickly runs out of empty tables.
>
> **🌍 Real-World Use Case:** During a massive Amazon flash sale, poorly configured microservices opening a brand new HTTP connection for every single click will rapidly exhaust all available local ports, causing sudden connection failures.
