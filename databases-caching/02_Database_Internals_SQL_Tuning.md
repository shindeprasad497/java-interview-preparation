# 02. Database Internals, B-Tree Indexing & SQL Query Tuning

> **Navigation**: [Master Index](../README.md) | [Previous: Hibernate & JPA](01_Hibernate_JPA_Internals.md) | [Next: Transactions & Locking](03_Transactions_Locking_Isolation.md)

---

## 📌 Chapter Overview
This module explores **Relational Database Internals**, B-Tree vs. LSM-Tree storage engines, Clustered vs. Non-Clustered indexing, the **Leftmost Prefix Rule**, reading **`EXPLAIN ANALYZE`** execution plans, and resolving **Deep Pagination bottlenecks**.

---

## 1. Database Indexing Architecture: B-Tree vs. LSM-Tree

```
+-----------------------------------------------------------------------------------+
|                            B+ TREE INDEX STRUCTURE                                |
+-----------------------------------------------------------------------------------+
|                         [ Root Node: (50 | 100) ]                                 |
|                               /       |       \                                   |
|        [ Branch: (20 | 35) ]  [ Branch: (70 | 85) ]   [ Branch: (120 | 150) ]     |
|             /      \              /       \               /        \              |
|        [ 10, 15 ] [ 20, 30 ]  [ 60, 65 ] [ 70, 80 ]  [ 110, 115 ] [ 120, 140 ]    |
|        <================ Leaf Nodes (Doubly-Linked List) ================>        |
|        * Leaf nodes store actual table Row Pointers or Clustered Primary Keys     |
+-----------------------------------------------------------------------------------+
```

### Q1. Compare B-Tree (PostgreSQL/MySQL InnoDB) vs. LSM-Tree (Cassandra/RocksDB).
**Answer:**

| Feature | B+ Tree (RDBMS: MySQL, PostgreSQL) | LSM-Tree (Log-Structured Merge-Tree) |
| :--- | :--- | :--- |
| **Primary Strength** | **Fast Read Latency** ($O(\log N)$ point lookups & range queries) | **Ultra-High Write Throughput** |
| **Write Mechanism** | In-place page updates (Random disk I/O) | Append-only in-memory MemTable $\rightarrow$ flushed to SSTables |
| **Storage Structure**| Balanced tree on disk pages | Multi-level immutable sorted string tables |
| **Typical Engines** | PostgreSQL, MySQL (InnoDB), Oracle | Apache Cassandra, RocksDB, ScyllaDB |

> **💡 Simple Explanation:** A B-Tree is like a perfectly organized library shelf where you can find any book instantly, while an LSM-Tree is like a fast-moving inbox where you throw all notes into a pile to sort them later. B-Trees are great for finding specific items quickly, while LSM-Trees are built to handle massive amounts of new info coming in every second.
>
> **🌍 Real-World Use Case:** Use a B-Tree for banking apps where you need to look up a specific user transaction instantly. Use an LSM-Tree for a high-traffic logging system like Cassandra that records billions of sensor data points daily.

---

## 2. Clustered vs. Non-Clustered Index & Covering Indexes

### Q2. Explain Clustered Index vs. Non-Clustered (Secondary) Index.
**Answer:**
- **Clustered Index**: The actual table data is physically sorted and stored directly in the leaf pages of the index. A table can have **only one** clustered index (typically the Primary Key).
- **Non-Clustered (Secondary) Index**: Contains the indexed column values and a pointer back to the clustered index key.
  - Querying via secondary index requires **2 lookups**: Secondary index lookup $\rightarrow$ Clustered index lookup (**Bookmark / Table Lookup**).
- **Covering Index (Index-Only Scan)**: An index containing *all* columns requested by the `SELECT` and `WHERE` clauses. The database satisfies the query directly from index memory without touching table disk pages!

> **💡 Simple Explanation:** A clustered index is like the dictionary itself where the words are physically sorted, while a secondary index is like the index at the back of a textbook that points you to the right page. With a clustered index, you get the data right away, but with a secondary index, you have to look up the pointer first to find the actual content.
>
> **🌍 Real-World Use Case:** In a users table, the ID is the clustered index because it organizes the physical storage. Email is a secondary index; searching by email forces the database to find the ID first, then jump to the user record.

---

## 3. The Composite Index Leftmost Prefix Rule

### Q3. How does the Leftmost Prefix Rule work for composite indexes?
**Answer:**
If you create a composite index on 3 columns: `CREATE INDEX idx_user ON orders(status, created_at, user_id);`

```
  INDEX ON (status, created_at, user_id):
  -------------------------------------------------------------
  Query Condition                                     Uses Index?
  -------------------------------------------------------------
  WHERE status = 'PAID'                              -> YES (Full prefix)
  WHERE status = 'PAID' AND created_at > '2026-01-01' -> YES (Prefix match)
  WHERE status = 'PAID' AND user_id = 42              -> PARTIAL (Uses status only)
  WHERE created_at > '2026-01-01'                    -> ❌ NO (Leftmost column missing!)
  WHERE user_id = 42                                 -> ❌ NO (Leftmost column missing!)
```

> **💡 Simple Explanation:** Think of it like looking for a person in a phone book: you must know their Last Name first to narrow it down, then First Name, then Middle Initial. If you try to skip the Last Name and search by Middle Initial alone, you are essentially scanning the entire book from start to finish.
>
> **🌍 Real-World Use Case:** In an e-commerce order system with an index on (Status, Date), searching by 'Status = Shipped' is lightning fast. However, searching only by 'Date' skips the first part of the index, making the search much slower.

---

## 4. Reading `EXPLAIN ANALYZE` Query Plans

### Q4. Compare `Seq Scan` vs. `Index Scan` vs. `Index Only Scan`.
**Answer:**
- **`Seq Scan` (Sequential Table Scan)**: Reads every page of the table from disk. Acceptable only for very small tables or queries fetching $>20\%$ of all rows.
- **`Index Scan`**: Traverses B-Tree index to find matching keys, then fetches rows from the table heap.
- **`Index Only Scan` (Fastest)**: Satisfies query completely from index memory without accessing table heap data.

> **💡 Simple Explanation:** A sequential scan is like reading an entire book to find one piece of info, whereas an index scan uses the table of contents to find the page. An index-only scan is like knowing the answer by just reading the table of contents without ever opening the book pages.
>
> **🌍 Real-World Use Case:** A full table scan is fine for a small list of country codes. A database uses an index-only scan for high-speed count queries, like counting how many orders an account has without checking the order details.

---

## 5. SQL Anti-Patterns & Deep Pagination Resolution

### Q5. Why is `LIMIT 10 OFFSET 1000000` slow? How do you fix Deep Pagination?
**Answer:**
- **The Problem**: With `OFFSET 1000000`, the database must scan, sort, and discard all 1,000,000 preceding rows before returning the next 10 rows $\rightarrow$ High CPU & Disk I/O.
- **Production Solution: Keyset (Seek) Pagination**: Use the last seen primary key or timestamp instead of `OFFSET`:

```sql
-- ❌ SLOW ANTI-PATTERN (Deep Pagination):
SELECT * FROM orders ORDER BY id ASC LIMIT 10 OFFSET 1000000;

-- ✅ PRODUCTION FAST FIX (Keyset / Seek Pagination):
SELECT * FROM orders WHERE id > 1000000 ORDER BY id ASC LIMIT 10;
```
*(Executes instantaneously in $O(\log N)$ via direct B-Tree index seek!)*

---

> **💡 Simple Explanation:** Asking for offset one million is like telling a waiter to walk past a million customers and ignore them before finally serving you. Using a 'keyset' is like telling the waiter exactly which table number to start at, letting them go straight to the right spot without waiting.
>
> **🌍 Real-World Use Case:** In a social media feed like Twitter or Instagram, use keyset pagination with the 'last_post_id' to load the next set of posts instantly, rather than using traditional page numbers that get slower as you scroll deeper.

> **Next Chapter**: [21 Transactions, Locking & Database Isolation Levels](03_Transactions_Locking_Isolation.md)

