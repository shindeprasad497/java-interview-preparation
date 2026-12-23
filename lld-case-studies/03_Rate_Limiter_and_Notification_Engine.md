# 03. LLD Case Studies: Rate Limiter, In-Memory File System & Notification Engine

> **Navigation**: [LLD Index](README.md) | [Previous: Splitwise & BookMyShow](02_Splitwise_and_BookMyShow.md)

---

### Q1. How do you design a pluggable In-Process Rate Limiter in Java?
**Answer:**
Define a clean `RateLimiter` interface (`boolean allowRequest(String key)`) backed by strategies: **TokenBucket**, **SlidingWindowLog**, or **FixedWindowCounter**, keyed in a `ConcurrentHashMap<String, Bucket>`.
- **Memory leak guard:** Periodically evict idle keys (or store buckets in a Caffeine cache with `expireAfterAccess`).
- **Thread safety:** Synchronize per-bucket state (or use `AtomicReference` CAS) — never lock the entire map!

> **💡 Simple Explanation:** Think of a bouncer at a club holding a separate clicker per VIP group — locking only that group's counter keeps everyone else moving smoothly instead of freezing the whole line.
>
> **🌍 Real-World Use Case:** API gateways (Kong, Stripe, Razorpay) apply per-API-key rate limiters to stop runaway retry scripts from taking down backend databases.

---

### Q2. How do you design an In-Memory File System (Composite Pattern)?
**Answer:**
Apply the **Composite Pattern**: both `File` (leaf holding content bytes) and `Directory` (container holding `Map<String, Node>`) implement a shared `FileSystemNode` interface — giving uniform `size()`, `delete()`, and `ls(path)` traversal!
- Path resolution walks `/` segments in **$O(\text{depth})$** (Trie-like folder tree!).

> **💡 Simple Explanation:** Your computer treats folders and files uniformly when checking size — right-clicking a folder sums everything inside it recursively, just like weighing a suitcase sums all smaller pouches inside.
>
> **🌍 Real-World Use Case:** Cloud drives (Google Drive, S3 prefix browsers), Linux VFS, and IDE project trees all use Composite + Trie-style path lookups.

---

### Q3. How do you design an extensible Notification Engine (Email, SMS, Push, Slack)?
**Answer:**
Combine **Strategy Pattern** (`NotificationChannel`) + **Template Method** (validate → check user preferences → rate-limit → render template → send → audit log) + **Async Queue (Kafka/RabbitMQ)** for retries & DLQ.
- **Idempotency key** prevents sending duplicate OTP/receipt SMS on consumer retries!

> **💡 Simple Explanation:** A notification engine works like a postal sorting hub — one desk accepts every message, checks *"Did this user mute SMS?"*, picks the right courier truck (Email, Push, WhatsApp), and keeps retrying if a road is blocked.
>
> **🌍 Real-World Use Case:** Uber, Swiggy, and banking apps dispatch OTPs (high-priority queue) separately from marketing promos (low-priority queue) so ads never delay a login OTP.
