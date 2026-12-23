# 01. LLD Case Studies: Parking Lot & Elevator System

> **Navigation**: [LLD Index](README.md) | [Master Index](../README.md) | [Next: Splitwise & BookMyShow](02_Splitwise_and_BookMyShow.md)

---

### Q1. How do you design an extensible Parking Lot system?
**Answer:**
Separate **domain entities** (`ParkingLot`, `Floor`, `Spot`, `Ticket`, `Vehicle`) from **swappable policies**:
- **Spot Assignment Strategy (`SpotAssignmentStrategy`):** Nearest-to-gate (Min-Heap per vehicle type!), lowest-floor-first, EV-charging priority.
- **Pricing Strategy (`PricingStrategy`):** Hourly, flat-rate, weekend surge, tiered billing.
- **Concurrency:** Use per-spot optimistic `@Version` or `ConcurrentHashMap` + atomic `compareAndSet(AVAILABLE, OCCUPIED)` so two entry gates never assign the **same spot**!

```java
public interface SpotAssignmentStrategy {
    Optional<ParkingSpot> findSpot(VehicleType type, Gate entryGate);
}
public interface PricingStrategy {
    BigDecimal calculateFee(Ticket ticket, Instant exitTime);
}
```

> **💡 Simple Explanation:** Think of a parking lot like a movie hall seat chart — the usher (`SpotAssignmentStrategy`) picks your seat, the cashier (`PricingStrategy`) calculates your bill, and a lock on each seat ensures two cars aren't given ticket `B-12` at the same second.
>
> **🌍 Real-World Use Case:** Airport and mall smart-parking platforms (Park+, Fastag lots) swap peak-hour pricing and EV-slot routing dynamically without changing core gate hardware code.

---

### Q2. How do you design a Multi-Elevator Dispatch System?
**Answer:**
Model elevators as a **state machine** (`IDLE`, `MOVING_UP`, `MOVING_DOWN`, `MAINTENANCE`) holding two sorted stop sets: `upQueue` (Min-Heap / `TreeSet`) and `downQueue` (Max-Heap / descending `TreeSet`).
- **Dispatch Algorithm (LOOK / SCAN):** Prefer elevators already moving *toward* the request floor in the same direction (prevents thrashing & minimizes wait time!).
- **Observer Pattern:** Floor buttons publish requests to an `ElevatorDispatcher` that picks the lowest-cost car.

> **💡 Simple Explanation:** Elevators act like a city bus going uptown — instead of turning around for every passenger yelling across the street, it finishes picking up everyone going the same way first, then reverses smoothly.
>
> **🌍 Real-World Use Case:** Modern skyscrapers and hospitals use SCAN/LOOK + destination-dispatch elevators (you pick your floor in the lobby) to cut peak rush-hour wait times by 30–50%.
