# System Design — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **3 guides** in system-design/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. Rate Limiters & Distributed Unique ID Generators — Internals & Trade-Offs](01_Rate_Limiters_ID_Generators_Internals.md)
- [02. Partitioning, Replication, Quorums & Fan-Out Internals](02_Partitioning_Replication_Quorums.md)
- [03. API Protocols, Load Balancing & CDN Architecture](03_API_Protocols_LoadBalancers_CDN.md)

---

## 01. Rate Limiters & Distributed Unique ID Generators — Internals & Trade-Offs

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. Token Bucket vs. Leaky Bucket vs. Sliding Window Counter — how do rate limiters compare?** | Think of Token Bucket like a coffee shop that hands out tokens to customers; if you have a token, you get served immediately, allowing a small rush. Leaky Bucket is like a funnel where water pours in fast but drips out at a steady, fixed speed to protect downstream systems. | Stripe and AWS public REST APIs use Token Bucket to let developers handle short bursts of traffic without crashing backend services. |
| **Q2. Why is UUID v7 replacing UUID v4 for PostgreSQL and MySQL primary keys?** | UUID v4 is like throwing books randomly onto a massive shelf, forcing the librarian to constantly shift everything around to make space. UUID v7 is like numbering books chronologically so every new book just neatly stacks right at the end of the shelf. | Large e-commerce platforms migrating massive order tables to PostgreSQL use UUID v7 to eliminate database index fragmentation and drastically reduce disk I/O bottlenecks. |
| **Q3. How does Twitter Snowflake generate 4 million unique 64-bit IDs per second without coordination?** | Imagine an army of cashiers across different counters who stamp every receipt with the exact current timestamp and their unique cashier number. Because every cashier combines time and their own ID, two receipts will never be identical, even without talking to each other. | Distributed messaging apps like Slack or Twitter use Snowflake IDs to generate millions of compact, time-sortable chat message identifiers across globally distributed servers. |

**Senior Gotchas & Tips:**
- In distributed systems, execute Redis rate-limit check-and-decrement inside an **atomic Lua script** — separate `GET` + `SET` causes race conditions under concurrency!
- **Trade-off:** UUID v7 exposes approximate creation timestamp — fine for internal orders/events, avoid if exact timestamp leakage is a security concern.
- Compare cleanly in interviews: **Snowflake** (8 bytes, needs worker ID registry) vs **UUID v7** (16 bytes, zero worker coordination) vs **ULID** (Crockford Base32 URL-safe string).

## 02. Partitioning, Replication, Quorums & Fan-Out Internals

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does the Quorum rule (`R + W > N`) guarantee strong read-after-write overlap?** | Imagine you store your secret diary in three different lockers. If you write your diary in at least two lockers and always check at least two lockers when reading, you are guaranteed to cross paths with your newest diary entry at least once. | Used in distributed databases like Amazon DynamoDB and Cassandra to ensure users always see their latest profile update or cart items, even if one server is temporarily sleeping. |
| **Q2. Synchronous vs. Asynchronous Replication — what breaks during failover?** | Synchronous replication is like handing out homework only after everyone in the group chat confirms they copied it down safely. Asynchronous replication is like dropping a voice note and driving away, hoping the other person heard it before their phone battery died. | Banking applications use synchronous replication for money transfers so no data is ever lost, while analytics dashboards use asynchronous replication to quickly log clicks without slowing down your shopping experience. |
| **Q3. Feed Design: Fan-Out-on-Write vs. Fan-Out-on-Read (The Celebrity Problem)?** | Fan-out-on-write is like mailing a printed photo directly to every single friend's mailbox the second you take it, which takes forever if you are a celebrity with millions of friends. Fan-out-on-read is like keeping the photo in your own album and letting friends flip through it whenever they visit your house. | X and Instagram use a hybrid approach where normal friend posts are pushed to timelines instantly, but Justin Bieber's posts are pulled dynamically only when you visit his profile page. |

**Senior Gotchas & Tips:**
- **Subtle Gotcha:** Even when `R + W > N`, concurrent writes, clock skew, or **sloppy quorum** during network partitions can still return stale reads — combine with **read repair**, **anti-entropy Merkle trees**, and **vector clocks / LWW**.
- **Classic Production Incident:** Promoting an async replica during split-brain can trigger **lost writes or duplicate auto-increment keys** unless old leader is fenced (STONITH / epoch numbers).
- Naming the **hybrid push/pull split for hot celebrities** is the textbook senior/staff signal in feed and notification system design rounds.

## 03. API Protocols, Load Balancing & CDN Architecture

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. REST vs. gRPC vs. GraphQL vs. WebSockets vs. SSE — when does each win?** | Think of REST like ordering from a standard restaurant menu, while gRPC is like a direct walkie-talkie between kitchen chefs. WebSockets act like an open phone call where both sides talk at once, and SSE is like a radio broadcast where only the station talks to you. | ChatGPT uses SSE for streaming AI text responses word-by-word, WhatsApp uses WebSockets for instant messaging, and public weather apps use REST. |
| **Q2. L4 vs. L7 Load Balancing — internal trade-offs?** | L4 is like a security guard at the highway toll gate who just counts cars by weight and color without opening the trunk. L7 is like an airport customs officer who carefully checks your passport, bags, and destination tickets. | An L7 load balancer inspects incoming Swiggy requests to route `/checkout` traffic to payment servers and `/ai` traffic to recommendation pods. |
| **Q3. How do CDNs accelerate dynamic and static traffic?** | A CDN is like opening mini grocery franchise stores in every neighborhood so people do not have to drive to the main central warehouse for common items. An origin shield is like a middle stockroom that prevents thousands of neighborhood stores from calling the main warehouse all at the same time. | Netflix caches movie poster images on edge servers worldwide so they load instantly, while keeping user account settings dynamic and fresh from the main database. |

**Senior Gotchas & Tips:**
- For **AI token streaming**, prefer **SSE** over WebSockets — it works natively over standard HTTP/2/3, auto-reconnects, and plays cleanly with load balancers and proxies!
- Always flag the **HTTP/2 + L4 pinning trap** in Kubernetes/gRPC interviews — it's one of the most common real-world scaling bugs.
- Never cache personalized `Authorization` responses publicly — always include `Vary` headers and `Cache-Control: private` or `no-store` for authenticated payloads!
