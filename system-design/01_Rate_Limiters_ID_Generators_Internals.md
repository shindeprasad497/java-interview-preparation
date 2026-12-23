# 01. Rate Limiters & Distributed Unique ID Generators — Internals & Trade-Offs

> **Navigation**: [System Design Index](README.md) | [Master Index](../README.md) | [Next: Partitioning & Quorums](02_Partitioning_Replication_Quorums.md)

---

### Q1. Token Bucket vs. Leaky Bucket vs. Sliding Window Counter — how do rate limiters compare?
**Answer:**

| Algorithm | Burst Handling | Memory | Accuracy | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | **Allows controlled bursts** | $O(1)$ per key | High | Public REST APIs (AWS, Stripe) |
| **Leaky Bucket** | Smooths bursts to constant rate | Queue/buffer | High | Traffic shaping, protecting fragile DBs |
| **Fixed Window** | **2× spike at window boundary!** | $O(1)$ per key | Low | Simple internal quotas |
| **Sliding Window Counter** | Smooths boundary spikes | $O(1)$ (2 counters) | Very High | Distributed Redis + Lua rate limiters |

> [!TIP]
> In distributed systems, execute Redis rate-limit check-and-decrement inside an **atomic Lua script** — separate `GET` + `SET` causes race conditions under concurrency!

> **💡 Simple Explanation:** Think of Token Bucket like a coffee shop that hands out tokens to customers; if you have a token, you get served immediately, allowing a small rush. Leaky Bucket is like a funnel where water pours in fast but drips out at a steady, fixed speed to protect downstream systems.
>
> **🌍 Real-World Use Case:** Stripe and AWS public REST APIs use Token Bucket to let developers handle short bursts of traffic without crashing backend services.

---

### Q2. Why is UUID v7 replacing UUID v4 for PostgreSQL and MySQL primary keys?
**Answer:**
- **UUID v4 (128-bit random):** Random inserts scatter across **random B+Tree leaf pages**, causing massive page splits, index bloat, and disk I/O thrashing on tables > 50M rows!
- **UUID v7 (RFC 9562):** Embeds a **48-bit Unix millisecond timestamp** in the most-significant bits + random tail → **time-ordered (k-sortable)** inserts append cleanly to the right edge of B+Tree indexes while remaining globally unique!

```java
// UUID v7 gives monotonic B+Tree locality + no central coordinator!
// Structure: [ 48-bit timestamp ms | ver=7 | rand | var | rand ]
```

> [!TIP]
> **Trade-off:** UUID v7 exposes approximate creation timestamp — fine for internal orders/events, avoid if exact timestamp leakage is a security concern.

> **💡 Simple Explanation:** UUID v4 is like throwing books randomly onto a massive shelf, forcing the librarian to constantly shift everything around to make space. UUID v7 is like numbering books chronologically so every new book just neatly stacks right at the end of the shelf.
>
> **🌍 Real-World Use Case:** Large e-commerce platforms migrating massive order tables to PostgreSQL use UUID v7 to eliminate database index fragmentation and drastically reduce disk I/O bottlenecks.

---

### Q3. How does Twitter Snowflake generate 4 million unique 64-bit IDs per second without coordination?
**Answer:**
Snowflake packs 4 fields into a single **64-bit signed integer** (half the size of UUID!):
`[ 1 unused bit | 41-bit timestamp (~69 yrs) | 10-bit worker ID (1024 nodes) | 12-bit sequence (4096/ms/node) ]`

- **Pros:** Compact `BIGINT` indexes, time-sortable, zero DB round-trips.
- **Gotcha (Clock Skew):** If NTP jumps system clock backward, duplicate IDs can occur — mitigate by rejecting/waiting until clock catches up or using **monotonic clock guards**.

> [!TIP]
> Compare cleanly in interviews: **Snowflake** (8 bytes, needs worker ID registry) vs **UUID v7** (16 bytes, zero worker coordination) vs **ULID** (Crockford Base32 URL-safe string).

> **💡 Simple Explanation:** Imagine an army of cashiers across different counters who stamp every receipt with the exact current timestamp and their unique cashier number. Because every cashier combines time and their own ID, two receipts will never be identical, even without talking to each other.
>
> **🌍 Real-World Use Case:** Distributed messaging apps like Slack or Twitter use Snowflake IDs to generate millions of compact, time-sortable chat message identifiers across globally distributed servers.
