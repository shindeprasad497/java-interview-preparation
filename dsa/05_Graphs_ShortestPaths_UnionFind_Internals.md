# 05. Graphs, Shortest Paths & Union-Find — Internal Working, Features & Use Cases

> **Navigation**: [DSA Index](README.md) | [Previous: Heaps & Priority Queues](04_Heaps_PriorityQueues_Internals.md) | [Next: Searching, Sorting, DP & Greedy](06_DynamicProgramming_Greedy_Searching_Sorting_Internals.md)

---

## 📌 Chapter Overview
How **Graphs** are represented in memory, how **BFS/DFS**, **Topological Sort**, **Dijkstra / Bellman-Ford / A\***, **Minimum Spanning Trees**, and **Union-Find (DSU)** work internally, and how backend engineers use them in dependency graphs, routing, and fraud detection.

---

### Q1. Adjacency Matrix vs. Adjacency List — how do memory and cache trade-offs compare?
**Answer:**

| Feature | Adjacency Matrix (`boolean[V][V]`) | Adjacency List (`List<List<Edge>>`) |
| :--- | :--- | :--- |
| **Space** | **$O(V^2)$** (wasteful for sparse graphs!) | **$O(V + E)$** (optimal for real-world networks) |
| **Check edge `(u, v)`** | **$O(1)$** | $O(\text{degree}(u))$ |
| **Iterate neighbors of `u`** | $O(V)$ | $O(\text{degree}(u))$ |
| **Real-World Fit** | Dense graphs, small state machines | Social graphs, web links, road maps, microservices |

> [!TIP]
> Real-world graphs (1M users, ~100 friends each) are **sparse**: an Adjacency Matrix would demand **1 TB of RAM**, while an Adjacency List needs only **~800 MB**!

---

### Q2. BFS vs. DFS — internal mechanism, memory profile, and use cases?
**Answer:**
- **BFS (Breadth-First Search):** Uses a **FIFO Queue** (`ArrayDeque`), exploring level-by-level.
  - **Guarantee:** Finds the **shortest path** in any **unweighted** graph.
  - **Memory:** $O(\text{max width})$ (huge on wide social graphs!).
  - **Use Cases:** Shortest hop count, "degrees of separation", network broadcast, garbage collection copying.
- **DFS (Depth-First Search):** Uses a **Stack / Call Stack**, plunging down one branch before backtracking.
  - **Memory:** $O(\text{max depth})$ (tiny on wide shallow graphs; watch `StackOverflowError` on deep chains!).
  - **Use Cases:** Cycle detection, connected components, maze/AST traversal, GC mark phase, reachability.

> [!TIP]
> Always mention **iterative DFS with explicit `ArrayDeque`** in production code so a 100k-node chain never crashes the JVM with `StackOverflowError`!

---

### Q3. How does Topological Sort (Kahn's Algorithm) detect circular dependencies?
**Answer:**
Given a **Directed Acyclic Graph (DAG)** of tasks (`A → B` means `A` must finish before `B`):
1. Compute `inDegree` (prerequisite count) for every node.
2. Push all `inDegree == 0` nodes into a queue.
3. Repeatedly pop a node, emit it, and decrement `inDegree` of its dependents (enqueue any that hit `0`).
4. **Cycle Detection Bonus:** If emitted count **< total nodes**, a **circular dependency exists!**

> [!TIP]
> **Production Use Cases:** **Maven / Gradle build ordering**, **Spring IoC bean initialization order**, **Airflow / Temporal / CI workflow DAGs**, spreadsheet formula recalculation, database migration ordering.

---

### Q4. Dijkstra vs. Bellman-Ford vs. A\* — when does each shortest-path algorithm win?
**Answer:**

| Algorithm | Negative Weights? | Time Complexity | Key Mechanism | Real-World Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Dijkstra** | **No!** (fails silently) | $O((V+E)\log V)$ | Greedy Min-Heap frontier | Service mesh routing, telecom, road networks |
| **Bellman-Ford** | **Yes** (detects neg cycles!) | $O(V \cdot E)$ | Relaxes all edges `V-1` times | Currency arbitrage detection, BGP-style routing |
| **A\*** | **No** | Depends on heuristic | Dijkstra + admissible heuristic `h(n)` | Google Maps / Uber GPS, game AI pathfinding |

> [!TIP]
> **Why Dijkstra breaks on negative edges:** Once a node is popped from the Min-Heap, Dijkstra assumes its distance is final — a later negative edge invalidates that invariant!

---

### Q5. How does Union-Find (Disjoint Set Union) achieve nearly $O(1)$ dynamic connectivity?
**Answer:**
**DSU** tracks disjoint groups using a parent array where each group shares one root representative:
1. **Path Compression (`find`):** Every node visited during `find(x)` re-points directly to the root — flattening the tree!
2. **Union by Rank / Size (`union`):** Always attach the shorter/smaller tree under the taller/larger root.

Combined amortized cost per operation: **$O(\alpha(N))$** (Inverse Ackermann function — **≤ 4 for any `N` in the known universe!**).

> [!TIP]
> **Production Use Cases:** **Fraud ring clustering** (shared device/IP/card graphs), Kruskal's Minimum Spanning Tree, dynamic network connectivity, image segmentation, detecting redundant graph edges in real time.
