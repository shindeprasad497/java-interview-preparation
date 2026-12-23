# 03. API Protocols, Load Balancing & CDN Architecture

> **Navigation**: [System Design Index](README.md) | [Previous: Partitioning & Quorums](02_Partitioning_Replication_Quorums.md)

---

### Q1. REST vs. gRPC vs. GraphQL vs. WebSockets vs. SSE — when does each win?
**Answer:**

| Protocol | Transport / Format | Direction | Best Production Use Case |
| :--- | :--- | :--- | :--- |
| **REST** | HTTP/1.1–3 + JSON | Request/Response | Public APIs, browser clients, cacheable CRUD |
| **gRPC** | HTTP/2 + Protobuf | Full-duplex streaming | Internal microservice-to-microservice low latency |
| **GraphQL** | HTTP + JSON query | Client-shaped fetch | Mobile apps / BFF avoiding over/under-fetching |
| **WebSockets** | Persistent TCP/TLS | Bidirectional | Chat, multiplayer, collaborative editors |
| **SSE (Server-Sent Events)** | HTTP stream | **Server → Client** | **LLM token streaming**, live notifications, stock tickers |

> [!TIP]
> For **AI token streaming**, prefer **SSE** over WebSockets — it works natively over standard HTTP/2/3, auto-reconnects, and plays cleanly with load balancers and proxies!

---

### Q2. L4 vs. L7 Load Balancing — internal trade-offs?
**Answer:**
- **L4 (Transport Layer — TCP/UDP):** Forwards raw packets by IP/port without parsing HTTP → **ultra-fast, lowest CPU**, cannot route by URL path/header/cookie.
- **L7 (Application Layer — HTTP/gRPC):** Terminates TLS, inspects headers/JWT/paths (`/api/orders` vs `/api/ai`) → enables **canary routing, A/B testing, auth, rate limiting**.
- **Important HTTP/2 Gotcha:** L4 balances per **TCP connection** — so all multiplexed HTTP/2/gRPC calls from one client stick to **1 backend pod**! Use **L7 gRPC-aware LB** or client-side load balancing!

> [!TIP]
> Always flag the **HTTP/2 + L4 pinning trap** in Kubernetes/gRPC interviews — it's one of the most common real-world scaling bugs.

---

### Q3. How do CDNs accelerate dynamic and static traffic?
**Answer:**
- **Static Assets:** Cached at edge PoPs close to users using `Cache-Control: public, max-age=31536000, immutable` + **content-hashed filenames** (`app.a83f2c.js`) for instant cache busting.
- **Dynamic Acceleration:** Edge maintains warm persistent TLS/HTTP/3 connections back to origin + **Anycast BGP routing** picks the geographically nearest healthy PoP.
- **Origin Shield:** Adds a single regional cache tier in front of your origin so cache misses from 100 edge PoPs collapse into **1 origin fetch** (anti-thundering herd).

> [!TIP]
> Never cache personalized `Authorization` responses publicly — always include `Vary` headers and `Cache-Control: private` or `no-store` for authenticated payloads!
