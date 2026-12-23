# System Design Internals & Building Blocks

> **Navigation**: [Master Index](../README.md) | [Study Roadmap](../STUDY_ROADMAP.md) | [Quick Revision](QUICK_REVISION.md)

Core **distributed system design building blocks** — internals, trade-offs, math, and production failure modes tested in senior/staff interviews.

## Modules
1. **[01 Rate Limiters & Distributed ID Generators](01_Rate_Limiters_ID_Generators_Internals.md)** — Token Bucket, Leaky Bucket, Sliding Window Counter, UUID v4 vs v7, Snowflake, ULID.
2. **[02 Partitioning, Replication, Quorums & Fan-Out](02_Partitioning_Replication_Quorums.md)** — Replication topologies, `R + W > N`, Sloppy Quorum, celebrity fan-out problem.
3. **[03 API Protocols, Load Balancers & CDN](03_API_Protocols_LoadBalancers_CDN.md)** — REST vs gRPC vs GraphQL vs WebSockets vs SSE, L4 vs L7 load balancing, CDN caching.
