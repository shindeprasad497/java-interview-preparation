# 22. Database Schema Migrations & Zero-Downtime Evolution

> **Navigation**: [Master Index](../README.md) | [Previous: Transactions & Locking](21_Transactions_Locking_Isolation.md) | [Next: Redis Caching & NoSQL](23_Redis_Caching_Patterns_NoSQL.md)

---

## 📌 Chapter Overview
This module explores **Database Version Control (Flyway vs. Liquibase)** in CI/CD automation and the **Expand-Contract (Parallel Run) Pattern** for performing non-breaking, zero-downtime schema migrations.

---

## 1. Flyway vs. Liquibase Comparison

| Feature | Flyway | Liquibase |
| :--- | :--- | :--- |
| **Migration Format** | Native SQL files (`.sql`) or Java code | XML, YAML, JSON, or SQL changeSets |
| **Learning Curve** | **Low / Intuitive** (Standard SQL syntax) | Moderate (Requires learning changeSet tags) |
| **Rollback Support** | Manual (or Flyway Teams Edition) | Native automated `<rollback>` tags |
| **Spring Boot Setup**| `org.flywaydb:flyway-core` | `org.liquibase:liquibase-core` |

---

## 2. Flyway Migration Versioning Conventions

```
 src/main/resources/db/migration/
 ├── V1__create_users_table.sql      (Versioned: Executes once in order)
 ├── V2__add_index_on_email.sql      (Versioned)
 ├── U2__undo_add_index_on_email.sql (Undo script)
 └── R__create_order_summary_view.sql(Repeatable: Re-runs whenever checksum changes)
```

- **`V<Version>__<Description>.sql`**: Versioned migrations applied sequentially. Tracked in table `flyway_schema_history`.
- **`R__<Description>.sql`**: Repeatable migrations (views, stored procedures) re-executed whenever their content changes.

---

## 3. Zero-Downtime Migrations: The Expand-Contract Pattern

### Q1. How do you rename a column or add a `NOT NULL` constraint without downtime?
**Answer:**
Directly executing `ALTER TABLE orders RENAME COLUMN email TO customer_email;` immediately breaks running application instances that still expect the old column name.

#### The 5-Step Expand-Contract Pattern:

```
  STEP 1: EXPAND                       STEP 2: PARALLEL RUN
  Add new nullable column               App writes to BOTH old & new cols;
  [ email ]  [ customer_email (NULL) ]   reads from old col.
                 |                                  |
                 v                                  v
  STEP 3: BACKFILL                     STEP 4: SWITCH READ
  Batch script copies historical data   App switches to read customer_email
  from old to new column.                           |
                                                    v
                                       STEP 5: CONTRACT
                                       Add NOT NULL to customer_email,
                                       drop old 'email' column safely!
```

1. **Step 1 (Expand - DB Migration)**: Add the new column `customer_email` as `NULLABLE`.
2. **Step 2 (Deploy Code v1)**: Application writes to *both* `email` and `customer_email`, but reads from `email`.
3. **Step 3 (Backfill Script)**: Run a background batch script to copy data from `email` to `customer_email` for old historical rows.
4. **Step 4 (Deploy Code v2)**: Switch application to read and write exclusively from `customer_email`.
5. **Step 5 (Contract - DB Migration)**: Add `NOT NULL` constraint to `customer_email` and drop the old `email` column.

> **💡 Simple Explanation:** Imagine remodeling a busy hotel lobby while guests are walking through; instead of shutting the whole entrance, you build a new door next to the old one first, guide people through it gradually, and only then tear down the old door.
>
> **🌍 Real-World Use Case:** When an e-commerce platform like Amazon renames a database column from username to email without breaking active shopping carts during a midnight flash sale.

---

### Q2. Why can adding an index or `NOT NULL` column lock production tables in PostgreSQL?
**Answer:**
A standard `CREATE INDEX` acquires a `SHARE` lock that **blocks all writes** (`INSERT`/`UPDATE`/`DELETE`) while scanning millions of rows. Use **`CREATE INDEX CONCURRENTLY`** (and run it outside a transaction!) so live traffic keeps writing.

```sql
-- ❌ Locks writes on a 50M-row table!
CREATE INDEX idx_orders_user ON orders (user_id);

-- ✅ Zero-downtime concurrent index build (non-transactional)
-- In Flyway: create paired V3__add_index.sql.conf with executeInTransaction=false
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_user ON orders (user_id);
```

> [!TIP]
> Never edit an already-applied Flyway migration file — Flyway verifies SHA checksums in `flyway_schema_history` and refuses to boot on mismatch!

> **💡 Simple Explanation:** Think of it like closing a busy supermarket checkout lane to install a new conveyor belt, which instantly traps everyone in line. By using concurrent operations, workers can install the belt while shoppers keep checking out.
>
> **🌍 Real-World Use Case:** A payment gateway like PhonePe or Paytm creating a database index for billions of transactions without freezing user wallet transfers.

---

### Q3. How do you safely backfill millions of rows without saturating database replication?
**Answer:**
Never run a single giant `UPDATE orders SET customer_email = email;` — it creates massive WAL spikes, dead tuples, and replica lag. Backfill in **throttled keyset batches** (e.g., 5,000 rows per commit):

```sql
UPDATE orders
SET customer_email = email
WHERE id BETWEEN :startId AND :endId
  AND customer_email IS NULL;
```

> [!TIP]
> Pair keyset backfills with a `pg_stat_replication` lag check and short sleep jitter between batches so live OLTP latency stays flat.

> **💡 Simple Explanation:** Instead of trying to move a giant mountain of furniture all at once and blocking the hallway, you move it in small, manageable boxes bucket by bucket with short coffee breaks in between.
>
> **🌍 Real-World Use Case:** Migrating old user profiles to a new encryption format on a streaming app like Netflix in small batches so video playback never lags.

---

### Q4. Should Spring Boot auto-run migrations on startup in multi-replica Kubernetes clusters?
**Answer:**
Both Flyway and Liquibase acquire a **distributed DB lock** so only one pod migrates at a time — *however*, running destructive migrations on startup can cause crash loops or slow rolling updates. Best practice for large teams is running migrations as a **pre-deploy CI/CD Job** (or Kubernetes `initContainer`) before app pods roll out.

```yaml
# Safer production pattern: run Flyway in CI/CD job, disable auto-migrate in app pods
spring:
  flyway:
    enabled: false
```

---

> **💡 Simple Explanation:** Imagine five store managers all trying to remodel the same store layout simultaneously on opening morning, leading to complete chaos. Instead, one head contractor finishes the renovation in advance before any staff or customers step inside.
>
> **🌍 Real-World Use Case:** Deploying a new microservice update in a Kubernetes cluster for a food delivery app like Swiggy where database upgrades run cleanly as a pre-check before pods launch.

> **Next Chapter**: [23 Redis Caching Patterns, Cache Failures & NoSQL](23_Redis_Caching_Patterns_NoSQL.md)

