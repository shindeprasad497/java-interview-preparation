# 02. Linked Lists, Stacks, Queues & Deques — Internal Working, Features & Use Cases

> **Navigation**: [DSA Index](README.md) | [Previous: Arrays & Hashing](01_Arrays_Strings_Hashing_Internals.md) | [Next: Trees, B+Tree & Tries](03_Trees_BST_AVL_RedBlack_BTree_Internals.md)

---

## 📌 Chapter Overview
Internal mechanics, memory overhead, and production trade-offs of **Linked Lists**, **Stacks**, **Queues**, **Deques (`ArrayDeque`)**, **Ring Buffers**, **Monotonic Stacks/Queues**, and **LRU / LFU Cache** internals.

---

### Q1. Why is `LinkedList` rarely faster than `ArrayList` or `ArrayDeque` in Java?
**Answer:**
Textbooks say `LinkedList` wins on insertions ($O(1)$), *assuming you already hold the node reference*. In reality:
- Every Java `LinkedList` node allocates a **24-byte object wrapper** (`prev`, `next`, `item` pointers + object header) on top of the element!
- Finding index `i` is **$O(N)$ pointer chasing**, triggering continuous CPU cache misses.
- Modern CPUs shift contiguous `ArrayList` blocks via SIMD (`System.arraycopy`) vastly faster than walking scattered heap nodes.

| Metric | `ArrayList` / `ArrayDeque` | `LinkedList` |
| :--- | :--- | :--- |
| **Memory per element** | ~4–8 bytes (reference slot) | **~24–32 bytes** (Node + 2 pointers + header) |
| **CPU Cache Locality** | Excellent (contiguous) | Poor (scattered heap allocations) |
| **Random Access** | $O(1)$ | $O(N)$ |
| **Queue/Deque Ops** | **$O(1)$ amortized (circular array)** | $O(1)$ (allocates Node every push!) |

> [!TIP]
> **Real-World Rule**: Use **`ArrayDeque`** (not `Stack`, not `LinkedList`) for almost every stack or queue in Java. Reserve doubly-linked nodes for **LRU caches** where a `HashMap` holds direct node pointers for true $O(1)$ splice/delete!

---

### Q2. How do Ring Buffers (Circular Arrays) work internally in high-throughput systems?
**Answer:**
A **Ring Buffer** wraps a fixed-size array into a circle using two monotonic counters: **`head` (consumer)** and **`tail` (producer)**, mapped via `index = counter & (capacity - 1)` (power-of-two capacity).

```
RING BUFFER (Capacity = 8, zero GC allocations after startup):
  [ 0:E4 | 1:E5 | 2:  | 3:  | 4:  | 5:E1 | 6:E2 | 7:E3 ]
            ^tail                   ^head
```

#### Key Features:
- **Zero Allocation / Zero GC Pressure:** Pre-allocated slots are overwritten in place.
- **Lock-Free Friendly:** Single-producer/single-consumer queues work using simple `volatile` / memory barriers with **no locks**.
- **False Sharing Protection:** Ultra-low-latency systems pad `head` and `tail` counters onto separate 64-byte cache lines (`@Contended`).

> [!TIP]
> **Production Use Cases:** **LMAX Disruptor** (millions of events/sec in trading engines), Log4j2 async loggers, network NIC packet rings, audio/video streaming buffers, TCP sliding windows.

---

### Q3. What are Stacks & Queues used for internally in the JVM, OS, and Distributed Systems?
**Answer:**
- **Stack (LIFO — Last-In, First-Out):**
  - **JVM Thread Call Stack:** Every method call pushes a stack frame (locals, operand stack, return address) and pops on return — overflow triggers `StackOverflowError`.
  - **Other Use Cases:** Expression parsing, compiler AST evaluation, browser Back button, Undo/Redo history, DFS traversal, backtracking.
- **Queue (FIFO — First-In, First-Out):**
  - Preserves arrival fairness and smooths traffic spikes (backpressure).
  - **Use Cases:** Tomcat/Executor task queues, Kafka/RabbitMQ brokers, BFS shortest-path waves, print/job spoolers, rate limiting buffers.

> [!TIP]
> Never use Java's legacy `java.util.Stack` class — it extends `Vector`, which wraps **every single method** in `synchronized`, adding pointless contention on single-threaded stacks!

---

### Q4. How does a Monotonic Stack or Monotonic Deque unlock $O(N)$ sliding-window analytics?
**Answer:**
A **monotonic structure** enforces strictly increasing or decreasing order inside a stack/deque by eagerly popping dominated elements before pushing a new value.

- Each element is **pushed once and popped at most once** → total amortized time across the entire stream is strictly **$O(N)$** (instead of $O(N \cdot K)$!).

| Variant | Keeps Elements Ordered | Classic Use Case |
| :--- | :--- | :--- |
| **Monotonic Stack** | Next Greater / Smaller element | Stock span analysis, latency spike lookback, histogram bounds |
| **Monotonic Deque** | Rolling Min / Max in window `K` | Real-time APM dashboards (max CPU/latency over last 60s), rate spike alerts |

> [!TIP]
> Mentioning **monotonic deque for $O(1)$ amortized rolling max latency** stands out immediately in senior observability and stream-processing interviews!

---

### Q5. How do LRU and LFU Caches work internally in $O(1)$ time?
**Answer:**
- **LRU (Least Recently Used) Cache:**
  - Combines a **`HashMap<Key, Node>`** ($O(1)$ lookup) with a **Doubly Linked List** ($O(1)$ move-to-head on access, $O(1)$ evict-tail on capacity overflow).
  - Java provides this out of the box via `LinkedHashMap(capacity, 0.75f, true)` + overriding `removeEldestEntry()`.
- **LFU (Least Frequently Used) Cache:**
  - Tracks **access frequency buckets** (`Map<Freq, DoublyLinkedList>` + `minFreq` pointer) so cold one-hit scans don't evict genuinely hot keys.
  - **Scan-Resistance Trade-off:** LRU suffers during big batch table scans; modern caches (Caffeine, Redis 4+) use **TinyLFU / W-TinyLFU** combining frequency sketching with recency!

> [!TIP]
> **Production Use Cases:** CPU page tables, CDN edge nodes, database buffer pools, Caffeine / Redis eviction policies (`allkeys-lru`, `allkeys-lfu`), DNS resolver caches.
