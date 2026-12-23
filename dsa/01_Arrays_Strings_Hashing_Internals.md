# 01. Arrays, Strings & Hashing — Internal Working, Features & Use Cases

> **Navigation**: [DSA Index](README.md) | [Master Index](../README.md) | [Next: Lists, Stacks & Queues](02_LinkedLists_Stacks_Queues_Deques_Internals.md)

---

## 📌 Chapter Overview
How **Arrays**, **Dynamic Arrays (`ArrayList`)**, **Strings**, **Hash Tables (`HashMap`)**, **Consistent Hashing**, and **Bloom Filters** actually work in memory — why CPU cache locality beats asymptotic hype, and where each shines in real production systems.

---

### Q1. How do Arrays work in memory, and why are they faster than Linked Structures?
**Answer:**
An array reserves a **single contiguous block of memory**. Element address calculation is pure arithmetic: `baseAddress + (index * elementSize)` — true $O(1)$ random access.

```
ARRAY (Contiguous — CPU Cache Friendly):
[ elem0 | elem1 | elem2 | elem3 | elem4 | elem5 ]  <-- Prefetched in one 64-byte cache line!

LINKED LIST (Scattered Heap Nodes — Cache Misses):
[ elem0 | *next ] --jump--> [ elem1 | *next ] --jump--> [ elem2 | *next ]
```

#### Key Features & Production Use Cases:
- **Spatial Locality:** Modern CPUs load memory in **64-byte cache lines**. Scanning an array sequentially hits L1/L2 cache ~95%+, often running **5×–20× faster** than pointer chasing even for the same $O(N)$.
- **Fixed Size Trade-off:** Inserting/deleting in the middle requires shifting elements ($O(N)$).
- **Use Cases:** Numeric/ML matrices, ring buffers, image/audio bytes, CPU-hot loops, batch DTO serialization.

> [!TIP]
> **Senior Insight:** On Java, `ArrayList` grows by **1.5×** when full (`oldCapacity + (oldCapacity >> 1)`). If you know the approximate size, pass `new ArrayList<>(expectedSize)` to eliminate repeated array copies and GC churn.

> **💡 Simple Explanation:** An array is like a row of theater seats where every seat is next to the other, allowing you to find any seat instantly if you know the row number. A linked structure is like a scavenger hunt where you have to visit each location to find the clue for the next one.
>
> **🌍 Real-World Use Case:** Arrays are used in high-performance image processing apps where every pixel needs to be accessed quickly in sequence. They are also standard for storing audio samples in music streaming apps where low latency is critical.

---

### Q2. How do Hash Tables (`HashMap`) resolve collisions and prevent $O(N)$ degradation?
**Answer:**
A hash table maps arbitrary keys to array bucket indices using `hash(key) & (capacity - 1)` (requires power-of-two capacity for fast bitmasking instead of expensive modulo `%`).

#### Internal Mechanics:
1. **Hash Spreading:** Java mixes upper bits into lower bits (`h ^ (h >>> 16)`) so poor user `hashCode()` implementations don't cluster in the same buckets.
2. **Collision Resolution (Separate Chaining):** Multiple keys hashing to the same bucket sit in a linked list.
3. **Treeification (Java 8+):** When one bucket hits **≥ 8 nodes** *and* table capacity is **≥ 64**, the bucket converts to a **Red-Black Tree** — capping worst-case lookup at $O(\log N)$ instead of $O(N)$ hash-collision DoS! (Untreeifies below 6.)
4. **Load Factor (default `0.75`):** Balances memory waste vs collision rate. Above `capacity * 0.75`, table doubles and rehashes.

| Strategy | How It Works | Trade-off | Used In |
| :--- | :--- | :--- | :--- |
| **Separate Chaining** | Bucket holds linked list / tree | Handles high load gracefully; extra pointer memory | Java `HashMap`, `ConcurrentHashMap` |
| **Open Addressing (Linear/Quadratic)** | Probe next free array slot | Great cache locality; degrades sharply > 0.7 load | Python `dict`, Rust `HashMap`, `ThreadLocalMap` |

> [!TIP]
> **Real-World Use Cases:** In-memory caches, session lookups, request deduplication, database hash joins, compiler symbol tables.

> **💡 Simple Explanation:** Think of a hash table like a massive mail sorting room with many cubbies; a hash function tells you exactly which cubby a letter goes into. If many letters end up in the same cubby, we organize them into a small, quick-lookup filing system to avoid digging through a messy pile.
>
> **🌍 Real-World Use Case:** HashMap is used in shopping carts to instantly find a specific product by its ID regardless of how many thousands of items are in the system. It ensures your checkout experience stays fast even during massive sales like Black Friday.

---

### Q3. How does Consistent Hashing work and why is modulo hashing broken in distributed systems?
**Answer:**
With naive `hash(key) % N`, adding or removing **1 server** changes `N` and remaps **~90% of all keys** — triggering a catastrophic **cache stampede** hitting your database!

```
          0° (Server A)
       /                \
  [key3]                [key1]
     |                    |
 270° (Server C)       90° (Server B)
       \                /
          180° [key2]
  Keys walk clockwise to the first Server (or Virtual Node).
```

#### Key Features:
- **Minimal Remapping:** Adding/removing a node moves only **$K / N$** keys (its immediate arc on the ring).
- **Virtual Nodes (vnodes):** Each physical machine gets 100–200 virtual points on the ring to eliminate hot-spot skew and ensure even data distribution.
- **Production Use Cases:** Apache Cassandra, DynamoDB partitioning, Redis Cluster slots, CDNs, distributed rate limiters, sticky load balancing.

> [!TIP]
> In interviews, always pair Consistent Hashing with **virtual nodes** (e.g., 150 vnodes/server) — without them, small clusters suffer severe load imbalance!

> **💡 Simple Explanation:** Modulo hashing is like assigning seats to passengers on a bus where changing the number of buses forces everyone to switch seats. Consistent hashing puts everyone on a circular map so that adding or removing a bus only affects a tiny slice of passengers.
>
> **🌍 Real-World Use Case:** This is essential for services like Netflix or Discord to distribute user data across thousands of servers, ensuring that adding a new server doesn't force a massive system-wide reshuffle of data.

---

### Q4. How does a Bloom Filter work internally and why can it have false positives but never false negatives?
**Answer:**
A **Bloom Filter** is a compact **bit array of `m` bits** paired with **`k` independent hash functions** for ultra-fast probabilistic set membership.

#### Internal Working:
- **Insert `x`:** Compute `h1(x)..hk(x) mod m` and set those `k` bits to `1`.
- **Query `x`:** Check those `k` bits.
  - If **any bit is `0`** → `x` is **100% definitely NOT present** (zero false negatives!).
  - If **all bits are `1`** → `x` is **probably present** (other keys may have flipped those same bits = false positive).

#### Limitations & Variants:
- Standard Bloom Filters **cannot delete** items (clearing a bit breaks overlapping keys) — use a **Counting Bloom Filter** or **Cuckoo Filter** when deletion is required.
- **Memory Magic:** Storing 100 million keys at ~1% false-positive rate takes only **~120 MB** (vs gigabytes in a `HashSet`).

> [!TIP]
> **Production Use Cases:** Stopping Redis **cache penetration** attacks (random non-existent IDs), LSM-tree databases (Cassandra, RocksDB SSTables skipping disk reads), web crawlers deduplicating URLs, Safe Browsing malware checks.

> **💡 Simple Explanation:** A Bloom Filter is like a high-speed security guard at an event who keeps a list of 'definitely not invited' guests using a quick fingerprint check. It might accidentally let an uninvited person in, but it will never turn away someone who actually belongs on the list.
>
> **🌍 Real-World Use Case:** It is used in web browsers like Chrome to quickly check if a website is on a known malicious URL list, saving the system from performing a slow, expensive check against a massive master database every single time.

---

### Q5. Why does Java use Compact Strings & String Interning internally?
**Answer:**
- **Compact Strings (Java 9+):** Strings containing only Latin-1 characters store **1 byte per char (`byte[]` + `coder` flag)** instead of UTF-16 `char[]` (2 bytes/char) — cutting String heap footprint nearly **in half** for typical English/JSON/SQL enterprise apps!
- **String Pool:** Literals live in a deduplicated heap table so identical strings share one backing object.
- **Immutability Benefits:** Thread-safe by default, safe as `HashMap` keys (cached `hashCode()`), safe for security tokens/URLs/class names.

> [!TIP]
> Never call `.intern()` blindly on unbounded dynamic strings (user IDs, UUIDs, request bodies) — it balloons the fixed-size StringTable and slows GC pauses!

> **💡 Simple Explanation:** Compact strings are like using a smaller, optimized box for items that don't need extra space, while string interning is like a shared library where every copy of the same book points to one single physical copy to save shelf space. This keeps your application's memory usage low and efficient.
>
> **🌍 Real-World Use Case:** These optimizations are vital for large-scale enterprise microservices that process millions of JSON messages per second, ensuring they don't run out of memory just by storing repeating text like status codes or field names.
