# 02. LLD Case Studies: Splitwise & BookMyShow Seat Booking

> **Navigation**: [LLD Index](README.md) | [Previous: Parking Lot & Elevator](01_Parking_Lot_and_Elevator.md) | [Next: Rate Limiter & Notifications](03_Rate_Limiter_and_Notification_Engine.md)

---

### Q1. How do you model Splitwise expense splitting and debt simplification?
**Answer:**
- **Strategy Pattern for Splits:** `EqualSplit`, `ExactSplit`, `PercentSplit` (validate sum == total / 100% inside domain invariants using `BigDecimal`, **never `double`!**).
- **Net Balance Graph:** Track net balance per user (`+` owed money, `-` owes money).
- **Simplify Debts (Greedy Min-Cash-Flow):** Repeatedly pair the **largest debtor** with the **largest creditor** using a Max-Heap + Min-Heap → slashes total settlement transfers dramatically!

```java
public interface SplitStrategy {
    Map<String, BigDecimal> calculateShares(BigDecimal total, List<Participant> people);
}
```

> **💡 Simple Explanation:** Instead of Alice paying Bob, Bob paying Carol, and Carol paying Alice, Splitwise acts like a smart treasurer who cancels overlapping IOUs so the fewest people transfer money!
>
> **🌍 Real-World Use Case:** Group expense apps (Splitwise, Google Pay groups) and B2B inter-bank clearinghouses (net settlement) use exact `BigDecimal` math + net balance simplification daily.

---

### Q2. How do you prevent double-booking seats in BookMyShow?
**Answer:**
Use a **3-state seat reservation lifecycle**: `AVAILABLE` → `HELD (TTL 10 min)` → `BOOKED`.
1. User clicks seats → acquire temporary lock in **Redis (`SET seat:show123:A1 userId NX EX 600`)** *or* DB `SELECT ... FOR UPDATE` / `@Version`.
2. User completes payment within 10 minutes → atomically verify lock ownership, transition to `BOOKED`, emit confirmation event.
3. Payment fails / timer expires → TTL auto-releases `HELD` seats back to `AVAILABLE`!

> **💡 Simple Explanation:** Seat booking works like holding a concert ticket in a checkout basket with a 10-minute sand timer — nobody else can grab it while you pay, and if you walk away, the timer automatically puts it back on the shelf.
>
> **🌍 Real-World Use Case:** BookMyShow, IRCTC Tatkal, and airline reservation engines combine Redis TTL seat holds with DB `@Version` constraints so zero seats are ever double-sold during flash launches.
