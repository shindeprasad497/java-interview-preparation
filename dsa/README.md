# Data Structures & Algorithms (DSA) — Internal Working, Features & Use Cases

> **Navigation**: [Master Index](../README.md) | [Study Roadmap](../STUDY_ROADMAP.md) | [Quick Revision](QUICK_REVISION.md)

A **senior-interview focused DSA section** covering **how data structures and algorithms work internally**, their **memory layout, Java JDK implementations, complexity trade-offs, and real-world system use cases** — without LeetCode boilerplate.

---

## 📚 DSA Modules

1. **[01 Arrays, Strings & Hashing Internals](01_Arrays_Strings_Hashing_Internals.md)** — Contiguous memory & CPU cache locality, `ArrayList` growth, Hash Tables, collision resolution, load factor, `HashMap` treeification, Consistent Hashing, Bloom Filters.
2. **[02 Linked Lists, Stacks, Queues & Deques Internals](02_LinkedLists_Stacks_Queues_Deques_Internals.md)** — Pointer overhead vs array locality, `ArrayDeque` vs `LinkedList`, ring buffers, Monotonic Stack/Queue, LRU/LFU cache internals.
3. **[03 Trees, BST, Red-Black, B+Tree & Trie Internals](03_Trees_BST_AVL_RedBlack_BTree_Internals.md)** — BST skew, AVL vs Red-Black (`TreeMap`), B-Tree & B+Tree (DB disk pages), Trie / Radix Tree (routers & autocomplete), Segment & Fenwick Trees.
4. **[04 Heaps & Priority Queue Internals](04_Heaps_PriorityQueues_Internals.md)** — Array-backed binary heap layout, `heapify` $O(N)$ vs insert $O(N \log N)$, Java `PriorityQueue`, Top-K streaming & scheduler use cases.
5. **[05 Graphs, Shortest Paths & Union-Find Internals](05_Graphs_ShortestPaths_UnionFind_Internals.md)** — Matrix vs Adjacency List memory, BFS vs DFS, Topological Sort, Dijkstra vs Bellman-Ford vs A*, MST, Disjoint Set Union (path compression & rank).
6. **[06 Searching, Sorting, DP & Greedy Internals](06_DynamicProgramming_Greedy_Searching_Sorting_Internals.md)** — Binary Search invariants, Dual-Pivot QuickSort vs TimSort (`Arrays.sort`), Counting/Radix Sort, Memoization vs Tabulation, Greedy vs DP trade-offs.
7. **[07 Coding, Data Structures & Concurrency Challenges](07_Coding_Data_Structures_Problems.md)** — 15 classic hands-on Java coding problems (arrays, sliding window, stacks, LRU cache, concurrency).

---

## 🧭 Quick Selection Matrix (Which Structure Fits Your Use Case?)

| Problem / System Need | Best Data Structure / Algorithm | Typical Time | Real-World Use Case |
| :--- | :--- | :--- | :--- |
| Fast indexed reads, tight iteration | **Array / `ArrayList`** | $O(1)$ access | Time-series buffers, batch DTOs, CPU-hot loops |
| Fast key-value lookup | **Hash Table (`HashMap` / `ConcurrentHashMap`)** | $O(1)$ avg | Sessions, caches, deduplication, routing maps |
| Partition keys across servers | **Consistent Hashing Ring** | $O(\log N)$ | Redis Cluster, Cassandra, CDN sharding |
| Probabilistic "not present" check | **Bloom Filter** | $O(k)$ | Prevent Redis cache penetration, RocksDB SSTables |
| FIFO / LIFO / work queue | **`ArrayDeque` / Ring Buffer** | $O(1)$ amortized | Event loops, BFS queue, undo/redo, LMAX Disruptor |
| Bounded hot-key cache | **HashMap + Doubly Linked List (LRU)** | $O(1)$ | Local caches, CDN edge eviction, DNS cache |
| Sorted range queries (in-memory) | **Red-Black Tree (`TreeMap`) / Skip List** | $O(\log N)$ | Redis `ZSET`, leaderboards, order books |
| Disk-backed sorted index | **B+Tree** | $O(\log_B N)$ disk I/O | PostgreSQL, MySQL InnoDB indexes |
| Prefix lookup / URL matching | **Trie / Radix Tree** | $O(L)$ key length | Autocomplete, IP CIDR routing, HTTP routers |
| Repeated min/max extraction | **Binary Heap (`PriorityQueue`)** | $O(\log N)$ | Task timers, Dijkstra, Top-K streams |
| Build/task ordering with dependencies | **Topological Sort (Kahn's)** | $O(V + E)$ | Maven/Gradle builds, Spring bean graph, Airflow DAGs |
| Dynamic connectivity & cycles | **Union-Find (DSU)** | $O(\alpha(N))$ | Fraud clusters, network partitions, Kruskal MST |
| Shortest weighted path | **Dijkstra (non-neg) / Bellman-Ford (neg)** | $O((V+E)\log V)$ | Maps/GPS routing, microservice mesh routing |
| Optimal substructure w/ overlaps | **Dynamic Programming** | Varies | Text diffing, query optimizers, route planning |
