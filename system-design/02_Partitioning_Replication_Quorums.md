# 02. Partitioning, Replication, Quorums & Fan-Out Internals

> **Navigation**: [System Design Index](README.md) | [Previous: Rate Limiters & IDs](01_Rate_Limiters_ID_Generators_Internals.md) | [Next: API Protocols & LB](03_API_Protocols_LoadBalancers_CDN.md)

---

### Q1. How does the Quorum rule (`R + W > N`) guarantee strong read-after-write overlap?
**Answer:**
In leaderless / Dynamo-style replication with **`N` replicas**, **`W` write acks**, and **`R` read responses**:
- Whenever **`R + W > N`**, the read quorum and write quorum are mathematically guaranteed to **overlap by at least 1 replica** holding the newest version!
- Example (`N = 3`): `W = 2, R = 2` (balanced), `W = 3, R = 1` (fast reads, slower writes), `W = 1, R = 3` (fast writes).

> [!TIP]
> **Subtle Gotcha:** Even when `R + W > N`, concurrent writes, clock skew, or **sloppy quorum** during network partitions can still return stale reads — combine with **read repair**, **anti-entropy Merkle trees**, and **vector clocks / LWW**.

> **💡 Simple Explanation:** Imagine you store your secret diary in three different lockers. If you write your diary in at least two lockers and always check at least two lockers when reading, you are guaranteed to cross paths with your newest diary entry at least once.
>
> **🌍 Real-World Use Case:** Used in distributed databases like Amazon DynamoDB and Cassandra to ensure users always see their latest profile update or cart items, even if one server is temporarily sleeping.

---

### Q2. Synchronous vs. Asynchronous Replication — what breaks during failover?
**Answer:**
- **Synchronous:** Leader waits for follower ack before replying `200 OK` → **zero data loss**, higher write latency, blocks if follower goes down.
- **Asynchronous:** Leader replies immediately → **low latency**, **risks losing committed writes** if leader crashes before replicating!
- **Semi-Synchronous (Production Sweet Spot):** Wait for **at least 1 follower** ack synchronously; replicate to remaining followers asynchronously.

> [!TIP]
> **Classic Production Incident:** Promoting an async replica during split-brain can trigger **lost writes or duplicate auto-increment keys** unless old leader is fenced (STONITH / epoch numbers).

> **💡 Simple Explanation:** Synchronous replication is like handing out homework only after everyone in the group chat confirms they copied it down safely. Asynchronous replication is like dropping a voice note and driving away, hoping the other person heard it before their phone battery died.
>
> **🌍 Real-World Use Case:** Banking applications use synchronous replication for money transfers so no data is ever lost, while analytics dashboards use asynchronous replication to quickly log clicks without slowing down your shopping experience.

---

### Q3. Feed Design: Fan-Out-on-Write vs. Fan-Out-on-Read (The Celebrity Problem)?
**Answer:**
- **Fan-Out-on-Write (Push):** When User A posts, push post ID into every follower's Redis timeline cache → **$O(1)$ blazing-fast reads**, explodes when a **celebrity with 50M followers** posts!
- **Fan-Out-on-Read (Pull):** Compute timeline dynamically at read time by merging followed users → **zero write amplification**, slower reads.
- **Hybrid Solution (X / Instagram):** Push for normal accounts (<10k followers), **pull & merge** for celebrities at read time!

> [!TIP]
> Naming the **hybrid push/pull split for hot celebrities** is the textbook senior/staff signal in feed and notification system design rounds.

> **💡 Simple Explanation:** Fan-out-on-write is like mailing a printed photo directly to every single friend's mailbox the second you take it, which takes forever if you are a celebrity with millions of friends. Fan-out-on-read is like keeping the photo in your own album and letting friends flip through it whenever they visit your house.
>
> **🌍 Real-World Use Case:** X and Instagram use a hybrid approach where normal friend posts are pushed to timelines instantly, but Justin Bieber's posts are pulled dynamically only when you visit his profile page.
