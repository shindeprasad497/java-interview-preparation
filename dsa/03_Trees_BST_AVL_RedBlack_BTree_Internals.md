# 03. Trees, BST, Red-Black, B+Tree & Trie — Internal Working, Features & Use Cases

> **Navigation**: [DSA Index](README.md) | [Previous: Lists, Stacks & Queues](02_LinkedLists_Stacks_Queues_Deques_Internals.md) | [Next: Heaps & Priority Queues](04_Heaps_PriorityQueues_Internals.md)

---

## 📌 Chapter Overview
How hierarchical data structures power **Java collections**, **relational databases**, **API gateways**, and **analytics engines** — covering **BSTs**, **AVL vs. Red-Black Trees**, **B-Trees & B+Trees**, **Tries / Radix Trees**, and **Segment / Fenwick Trees**.

---

### Q1. Why do unbalanced Binary Search Trees (BSTs) fail, and how do AVL vs. Red-Black Trees compare?
**Answer:**
Inserting sorted keys (`1, 2, 3, 4, 5`) into a plain BST degrades it into a **linked list** — lookup collapses from $O(\log N)$ to **$O(N)$**! Self-balancing trees prevent skew via **rotations**.

| Feature | AVL Tree | Red-Black Tree |
| :--- | :--- | :--- |
| **Balance Rule** | Subtree heights differ by **≤ 1** | Longest path ≤ **2×** shortest path (color rules) |
| **Rotations on Insert/Delete** | More rotations (stricter balance) | **Fewer rotations** (at most 2 on insert, 3 on delete) |
| **Lookup Speed** | Slightly faster (shallower tree) | Slightly slower constant factor |
| **Best Workload** | **Read-heavy** in-memory lookups | **Mixed read/write** (balanced updates) |
| **JDK / OS Usage** | Niche read-heavy indexes | Java **`TreeMap`**, **`TreeSet`**, `HashMap` tree bins, Linux CFS scheduler |

> [!TIP]
> **Interview Gold:** Java chose **Red-Black Trees** over AVL specifically because general-purpose maps see frequent inserts and deletes where fewer rebalancing rotations win overall.

---

### Q2. How do B-Trees and B+Trees work, and why do PostgreSQL/MySQL never use Red-Black Trees on disk?
**Answer:**
Disk/SSD reads occur in **fixed pages (4 KB – 16 KB)**, not single bytes. A binary tree node stores 1 key per hop, requiring ~30 random disk seeks for 1 billion rows!

A **B+Tree** packs **hundreds of keys per page** (high branching factor ~500), shrinking tree height for **1 billion rows to just 3–4 disk pages**!

```
B+TREE (Internal nodes = routing keys only; Leaf nodes = values + linked list):
              [ 30 | 70 ]
            /      |      \
     [10|20] -> [30|50] -> [70|90]   <-- Sequential range scans fly via leaf pointers!
```

#### B-Tree vs. B+Tree:
- **B-Tree:** Stores row data/pointers in *both* internal and leaf nodes (smaller fan-out per page).
- **B+Tree:** Internal nodes hold **only routing keys** → much higher fan-out; **all data lives in doubly-linked leaves** → super-fast `BETWEEN`, `ORDER BY`, and prefix range scans!

> [!TIP]
> **Production Use Cases:** PostgreSQL, MySQL InnoDB clustered indexes, SQLite, NTFS/ext4/Btrfs filesystems.

---

### Q3. How do Tries and Radix Trees (Compact Prefix Trees) power routers and autocomplete?
**Answer:**
A **Trie** splits keys character-by-character along tree edges. Lookup time is **$O(L)$** (where `L` is key length) — **independent of how many millions of keys exist!**

- **Trade-off:** Standard Tries waste memory on sparse single-child chains.
- **Radix Tree (Patricia Trie):** Compresses single-child chains into whole substring edges (e.g., `/api/v1/orders/` stored as one edge instead of 15 nodes!).

> [!TIP]
> **Production Use Cases:** HTTP routers (`Gin`, `Chi`, gateways), **longest-prefix-match IP CIDR routing** in network switches, search **autocomplete**, spell checkers, IDE symbol completion.

---

### Q4. When are Segment Trees and Fenwick Trees (Binary Indexed Trees) used?
**Answer:**
Prefix sum arrays give $O(1)$ range sums but take $O(N)$ to update an element. **Segment Trees** and **Fenwick Trees** support **both point updates and range queries in $O(\log N)$**!

| Structure | Memory | Operations | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Fenwick Tree (BIT)** | $O(N)$ (single array, bitwise `i & -i`) | Prefix/range sums & frequencies | Live leaderboards, dynamic frequency histograms |
| **Segment Tree** | $O(4N)$ (with lazy propagation) | Any associative op (min, max, sum, GCD) | Range min/max telemetry, interval updates, financial tick windows |

> [!TIP]
> Remember the **core distinction**: if you only need range **sums**, Fenwick Tree is simpler and uses 4× less memory; if you need range **min/max/GCD** or range assignments, use a Segment Tree!

---

### Q5. When does a Skip List beat a balanced Tree in distributed/concurrent systems?
**Answer:**
A **Skip List** layers probabilistic express lanes over a sorted linked list — achieving **$O(\log N)$** search/insert/delete without complex global rotations!

- **Concurrency Superpower:** Updating a Skip List touches only local forward pointers (far easier to implement **lock-free** than Red-Black Tree rotations!).
- **Production Use Cases:** **Redis Sorted Sets (`ZSET`)**, Java's **`ConcurrentSkipListMap`**, Apache Cassandra Memtables, RocksDB/LevelDB Memtables.
