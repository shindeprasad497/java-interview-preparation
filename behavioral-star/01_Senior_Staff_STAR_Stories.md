# 01. Senior & Staff Behavioral Rounds — STAR Story Playbook

> **Navigation**: [Behavioral Index](README.md) | [Master Index](../README.md)

---

### Q1. How do you answer "Tell me about your worst production outage" (Ownership & Blameless RCA)?
**Answer:**
Use **STAR** with **metrics + systemic fix**:
- **Situation/Task:** Peak-hour 504 outage (state exact impact, e.g., checkout latency hit 12s).
- **Action:** Stabilized first (rollback/feature flag/circuit breaker), isolated root cause via thread dump / Actuator / `EXPLAIN ANALYZE`, communicated clearly every 15 min, then added **automated prevention** (CI lint, timeout, alert, runbook).
- **Result:** MTTR cut from 45m → 8m, zero repeat incidents.

> **💡 Simple Explanation:** Interviewers aren't looking for someone who never breaks anything — they want the calm pilot who stabilizes the plane first, owns the mistake openly, and upgrades the checklist so it never happens again.
>
> **🌍 Real-World Use Case:** High-reliability orgs (Amazon, Google, Stripe) grade senior engineers heavily on blameless post-mortems and measurable preventive guardrails, not blaming teammates.

---

### Q2. How do you handle Technical Conflict or Disagreement with a Senior/Lead?
**Answer:**
Focus on **data, trade-offs, and "Disagree and Commit"**:
1. Restate the other person's concern accurately (shows listening!).
2. Frame options with **concrete benchmarks / POC / ADR** (latency, cost, timeline, maintenance).
3. Agree on reversible experiments (canary/feature flag) when uncertain.
4. Once decided, execute 100% — never undermine the team.

> **💡 Simple Explanation:** Turn *"my idea vs your idea"* into *"let's test both ideas on the whiteboard against our actual goal"* — numbers settle arguments way faster than egos.
>
> **🌍 Real-World Use Case:** When debating Kafka vs SQS or Microservices vs Spring Modulith, writing a 1-page ADR with traffic numbers and ops cost aligns product, dev, and SRE fast.

---

### Q3. How do you defend Refactoring / Tech Debt to Product Managers?
**Answer:**
Never say *"the code is ugly"* — translate tech debt into **business impact**:
- *"Skipping DB indexing now slows checkout by 400ms and risks outages on Diwali sale."*
- *"Spending 3 days fixing flaky CI cuts every feature delivery by 2 hours per engineer per week."*
- Propose **incremental ROI** (20% capacity per sprint or Boy-Scout rule while touching hot files) instead of a risky 3-month freeze rewrite!

> **💡 Simple Explanation:** Paying down tech debt is like servicing a delivery truck — managers hate taking it offline for a day until you show them the engine overheating costs 10× more during peak sales.
>
> **🌍 Real-World Use Case:** Top tech leads pair every major reliability fix with a business KPI (p99 latency, cloud bill savings, deploy frequency, or avoided incident cost).

---

### Q4. How do you mentor junior/mid engineers effectively (force multiplier)?
**Answer:**
- Review PRs with **"why" + alternatives** (distinguish *blocking bugs* from *nitpicks*).
- Pair debug real outages/thread dumps so they learn mental models, not just fixes.
- Delegate **bounded ownership** (small RFC/ADR + clear success criteria) and give credit visibly!

> **💡 Simple Explanation:** Great seniors don't just type faster than everyone else — they help five other engineers become confident enough to ship cleanly without waiting for them.
>
> **🌍 Real-World Use Case:** In fast-growing engineering teams, Staff/Lead promotions depend directly on multiplying team velocity, lowering bus factor, and building clear engineering standards.
