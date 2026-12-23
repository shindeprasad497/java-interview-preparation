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

---

### Q3. How does Twitter Snowflake generate 4 million unique 64-bit IDs per second without coordination?
**Answer:**
Snowflake packs 4 fields into a single **64-bit signed integer** (half the size of UUID!):
`[ 1 unused bit | 41-bit timestamp (~69 yrs) | 10-bit worker ID (1024 nodes) | 12-bit sequence (4096/ms/node) ]`

- **Pros:** Compact `BIGINT` indexes, time-sortable, zero DB round-trips.
- **Gotcha (Clock Skew):** If NTP jumps system clock backward, duplicate IDs can occur — mitigate by rejecting/waiting until clock catches up or using **monotonic clock guards**.

> [!TIP]
> Compare cleanly in interviews: **Snowflake** (8 bytes, needs worker ID registry) vs **UUID v7** (16 bytes, zero worker coordination) vs **ULID** (Crockford Base32 URL-safe string).
