# 04. Heaps & Priority Queues — Internal Working, Features & Use Cases

> **Navigation**: [DSA Index](README.md) | [Previous: Trees, B+Tree & Tries](03_Trees_BST_AVL_RedBlack_BTree_Internals.md) | [Next: Graphs & Union-Find](05_Graphs_ShortestPaths_UnionFind_Internals.md)

---

## 📌 Chapter Overview
How **Binary Heaps** pack a complete tree into a **zero-pointer flat array**, why `heapify` runs in **$O(N)$** instead of $O(N \log N)$, how Java's `PriorityQueue` behaves internally, and where heaps power real-world schedulers and streaming analytics.

---

### Q1. How is a Binary Heap stored internally without any node pointers?
**Answer:**
A Binary Heap is a **complete binary tree** (every level filled left-to-right), which guarantees zero gaps — so it maps directly onto a **plain contiguous array** using simple index math:

```
Array: [ 10, 15, 20, 30, 40, 50 ]   (Min-Heap: parent <= children)
Index:    0   1   2   3   4   5

For node at index i:
  • parent(i) = (i - 1) / 2
  • left(i)   = 2 * i + 1
  • right(i)  = 2 * i + 2
```

#### Key Operations:
- **Peek Min/Max:** **$O(1)$** (always index `0`).
- **Insert (`siftUp`):** Append at end and swap upward while violating heap order → **$O(\log N)$**.
- **Poll Min/Max (`siftDown`):** Swap root with last element, shrink size, sink downward → **$O(\log N)$**.
- **Arbitrary Search / Remove:** **$O(N)$** (heaps only maintain *partial* order, NOT global sorted order!).

> [!TIP]
> **Cache Win:** Because there are zero `left`/`right` object pointers, binary heaps enjoy great CPU cache locality and tiny memory overhead compared to balanced BSTs.

> **💡 Simple Explanation:** Think of it like a theater seating chart where every seat has a specific number. Instead of holding hands with their neighbors, each person just knows the math to find their parents or children by looking at their row position.
>
> **🌍 Real-World Use Case:** This array-based layout is used in high-performance system schedulers to quickly fetch the next task without the overhead of following heavy object pointers.

---

### Q2. Why is building a heap bottom-up (`heapify`) $O(N)$ instead of $O(N \log N)$?
**Answer:**
Inserting `N` elements one-by-one runs `siftUp` from the bottom (most nodes travel ~$\log N$ height) → **$O(N \log N)$**.

Bottom-up **Floyd's `heapify`** starts at index `N/2 - 1` and runs `siftDown`:
- **50% of nodes are leaves** (0 swaps!).
- **25% move at most 1 level**, 12.5% at most 2 levels...
- The geometric series $\sum_{h=0}^{\log N} \frac{N}{2^{h+1}} \cdot h$ converges strictly to **$O(N)$**!

> [!TIP]
> Java's `new PriorityQueue<>(collection)` uses this exact $O(N)$ bottom-up `heapify`! Never loop `pq.add(x)` when you already have the full collection.

> **💡 Simple Explanation:** Imagine cleaning up a messy store by starting from the back rows and working forward; since the items at the end are already mostly in place, you do way less work than if you started from the front and tried to push every single item into place individually.
>
> **🌍 Real-World Use Case:** Java's PriorityQueue uses this efficient batch process when you initialize it with a large collection of items, making your application startup much faster.

---

### Q3. What are the important quirks and gotchas of Java's `PriorityQueue`?
**Answer:**
1. **Min-Heap by default** (pass `Comparator.reverseOrder()` for Max-Heap).
2. **NOT thread-safe** — use `PriorityBlockingQueue` for concurrent producer/consumer workloads.
3. **Forbids `null` elements** (`NullPointerException`).
4. **Iterator order is NOT sorted!** `for (var x : pq)` walks the internal array in heap order — only repeated `pq.poll()` yields sorted output.
5. **Mutating priority fields after insertion corrupts the heap** — remove and re-insert instead!

> [!TIP]
> **Memory Note:** `PriorityQueue` backs onto an `Object[]` that grows by **+100% when small (<64)** and **+50% when larger**, and never shrinks automatically after spikes.

> **💡 Simple Explanation:** It's like a VIP line where the person with the highest priority is always served first, but the line doesn't look sorted if you walk down the hall and peek at it. You also can't change a person's priority while they are standing in line, or the whole queue gets confused.
>
> **🌍 Real-World Use Case:** In multi-threaded banking apps, developers must use PriorityBlockingQueue instead of standard PriorityQueue to prevent data corruption when multiple users update their account status at once.

---

### Q4. Where are Heaps & Two-Heap patterns used in real production systems?
**Answer:**

| Use Case | Heap Strategy | Why Heap Wins |
| :--- | :--- | :--- |
| **Top-K Trending / Errors** | Min-Heap of size `K` | $O(N \log K)$ time & **$O(K)$ RAM** (even on billions of events!) |
| **Streaming Median / P50** | Max-Heap (lower half) + Min-Heap (upper half) | $O(\log N)$ insert, $O(1)$ live median |
| **Delayed Task / Timer Schedulers** | Min-Heap keyed by `executeAt` | Java `ScheduledThreadPoolExecutor`, OS timers |
| **External K-Way Merge Sort** | Min-Heap of `K` file cursors | Sorting 100 GB logs with 512 MB RAM, LSM-tree compaction |
| **Dijkstra Shortest Path** | Min-Heap keyed by distance | Pops closest frontier vertex efficiently |

> [!TIP]
> In system design interviews, **Min-Heap of size K** is the go-to answer for *"Find Top 10 API endpoints by latency across 1 billion requests without sorting the whole stream!"*

> **💡 Simple Explanation:** Two-heaps are like two separate bins for a mailman: one for urgent mail and one for regular mail. By balancing the two, you can quickly find the middle point of all your incoming letters at any moment.
>
> **🌍 Real-World Use Case:** Streaming platforms like Netflix use this pattern to track the median latency of API calls across millions of users in real-time, helping them detect glitches before you even notice them.
