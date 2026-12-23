# 06. Searching, Sorting, Dynamic Programming & Greedy — Internal Working, Features & Use Cases

> **Navigation**: [DSA Index](README.md) | [Previous: Graphs & Union-Find](05_Graphs_ShortestPaths_UnionFind_Internals.md) | [DSA Index](README.md)

---

## 📌 Chapter Overview
How **Binary Search**, **Java's actual sorting algorithms (Dual-Pivot QuickSort & TimSort)**, **non-comparison sorts**, **Dynamic Programming (Memoization vs. Tabulation)**, and **Greedy algorithms** work under the hood — and when to pick each in real systems.

---

### Q1. How does Binary Search really work beyond sorted arrays, and what is the classic overflow bug?
**Answer:**
Binary Search eliminates **half the search space** every step ($O(\log N)$) on **any monotonic predicate** (`false, false, ..., true, true`) — not just plain arrays!

- **Overflow Bug:** `(low + high) / 2` silently overflows signed 32-bit `int` when `low + high > Integer.MAX_VALUE`!
- **Safe Midpoint:** `low + ((high - low) >>> 1)`.

> [!TIP]
> **Production Use Cases:** `git bisect` finding regression commits, database B+Tree page searches, **binary search on the answer** (capacity/rate tuning, minimum servers needed), log timestamp range lookup.

> **💡 Simple Explanation:** Think of it like searching for a name in a thick telephone directory by flipping to the middle and deciding which half to discard. It is a smart shortcut that ignores the half you know does not contain the answer, and the overflow bug is just like calculating the middle page number and accidentally going beyond the book's total pages.
>
> **🌍 Real-World Use Case:** GitHub uses this logic in git bisect to quickly pinpoint exactly which code change caused a system crash. Database engines also use it to rapidly locate specific records in B+Tree index structures.

---

### Q2. Which sorting algorithms does Java's JDK actually use internally?
**Answer:**
Java does **NOT** use textbook MergeSort or plain QuickSort — it picks **different hybrid engines** for primitives vs. objects:

| JDK Method | Algorithm Used | Time (Avg / Worst) | Stable? | Extra Space | Why Java Chose It |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Arrays.sort(int[])`** | **Dual-Pivot QuickSort** (2 pivots = 3 partitions) | $O(N \log N)$ / $O(N^2)$ guarded | **No** | $O(\log N)$ | Primitives have no identity (stability useless); unbeatable CPU cache speed! |
| **`Arrays.sort(Object[])` / `List.sort()`** | **TimSort** (MergeSort + InsertionSort hybrid) | $O(N \log N)$ / **$O(N)$ nearly sorted!** | **Yes** | $O(N)$ | Real-world data is often partially sorted ("runs"); preserves equal-key order! |
| **`Arrays.parallelSort()`** | **Fork/Join Parallel Merge-Sort** | Multi-core speedup | Same | $O(N)$ | Large arrays (> 8,192 elements) on multi-core servers |

> [!TIP]
> **Senior Interview Answer:** Knowing **Dual-Pivot QuickSort (primitives) vs TimSort (objects)** and **stability** (e.g., sorting employees by department then salary keeps relative order intact!) impresses interviewers instantly.

> **💡 Simple Explanation:** Java acts like a restaurant kitchen that uses a fast grill for simple meals (primitives) and a highly organized chef team for complex catering orders (objects). It chooses the tool based on the complexity of the order to ensure it is always fast and efficient.
>
> **🌍 Real-World Use Case:** When you sort a list of products by price on an e-commerce site, Java uses these internal algorithms to organize thousands of items in milliseconds. It ensures your search results load instantly even when there are many items to process.

---

### Q3. How do Counting Sort and Radix Sort beat the $O(N \log N)$ comparison lower bound?
**Answer:**
Any **comparison-based** sort requires at least $\Omega(N \log N)$ comparisons mathematically. **Non-comparison sorts** bypass comparisons entirely by bucketing directly on key digits/values:

- **Counting Sort:** **$O(N + K)$** when values fall inside a small known range `K` (e.g., HTTP status codes, ages, byte frequencies).
- **Radix Sort:** **$O(d \cdot (N + b))$** sorting fixed-width integers/UUIDs/IPs digit-by-digit using stable Counting Sort passes.

> [!TIP]
> **Trade-off:** Huge speedups for bounded integer keys, but costs extra memory ($O(N + K)$) and cannot sort arbitrary `Comparable` objects without key extraction.

> **💡 Simple Explanation:** Instead of playing a card game to see who is bigger, these algorithms treat data like sorting mail into bins labeled by zip code. Because they know the structure of the data beforehand, they can place everything in its correct spot in one go without comparing items to each other.
>
> **🌍 Real-World Use Case:** Network routers use this logic to sort huge batches of IP addresses or packet headers incredibly fast. It is also used in high-performance analytics systems to categorize events like HTTP status codes for real-time dashboards.

---

### Q4. Dynamic Programming: Memoization (Top-Down) vs. Tabulation (Bottom-Up)?
**Answer:**
Dynamic Programming applies when a problem has **two properties**:
1. **Optimal Substructure:** Optimal answer combines optimal answers to subproblems.
2. **Overlapping Subproblems:** Naive recursion recomputes identical subproblems exponentially.

| Dimension | Memoization (Top-Down) | Tabulation (Bottom-Up) |
| :--- | :--- | :--- |
| **Execution** | Recursion + `HashMap`/array cache | Iterative loops filling DP table |
| **Subproblems Solved** | Only reachable subproblems | Usually all subproblems |
| **Risk / Overhead** | **`StackOverflowError`** on deep inputs + call overhead | Zero recursion overhead; **space-optimizable** to $O(1)$ / $O(N)$! |
| **Best Fit** | Sparse / complex state spaces | Production hot paths & large `N` |

> [!TIP]
> **Production Use Cases:** `git diff` / Myers diff (LCS), spell-check edit distance, **SQL query join-order optimizers** (System R / PostgreSQL), compiler register allocation, inventory/knapsack optimization, regex/Viterbi decoding.

> **💡 Simple Explanation:** Memoization is like keeping a diary of every math problem you solve so you never have to recalculate the same one twice. Tabulation is like building a giant spreadsheet from the ground up, starting with the simplest facts to solve the big puzzle without needing any extra memory for notes.
>
> **🌍 Real-World Use Case:** Spell-checkers use these techniques to calculate the 'edit distance' between two words to suggest the correct spelling. They are also vital for SQL database optimizers to figure out the fastest way to join data tables.

---

### Q5. Greedy vs. Dynamic Programming — how do you decide which one applies?
**Answer:**
- **Greedy:** Picks the **locally best choice right now** and never looks back — fast ($O(N)$ or $O(N \log N)$), $O(1)$–$O(N)$ memory, **works only when the Greedy Choice Property holds**.
- **Dynamic Programming:** Evaluates **all overlapping sub-choices** to guarantee a global optimum when local choices mislead (e.g., coin change with `{1, 3, 4}` targeting `6`: Greedy picks `4+1+1 = 3 coins`; DP finds `3+3 = 2 coins`!).

> [!TIP]
> **Real-World Greedy Winners:** Huffman compression (gzip/ZIP), Dijkstra's frontier step, interval/meeting room scheduling, CDN task packing, CPU shortest-job-first scheduling.

> **💡 Simple Explanation:** A greedy person takes the biggest piece of cake immediately, hoping for the best outcome. Dynamic programming is the more careful approach that looks at the whole cake to ensure you get the absolute most total value, even if the first bite seems smaller.
>
> **🌍 Real-World Use Case:** Compression software like Gzip uses greedy algorithms to quickly pack data into smaller file sizes. Conversely, complex route planning for delivery apps uses dynamic programming to ensure a driver takes the mathematically shortest path across the city.
