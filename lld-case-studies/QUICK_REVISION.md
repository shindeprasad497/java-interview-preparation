# LLD Case Studies — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **3 guides** in `lld-case-studies/`.

## 01. LLD Case Studies: Parking Lot & Elevator System

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How do you design an extensible Parking Lot system?** | Think of a parking lot like a movie hall seat chart — the usher (`SpotAssignmentStrategy`) picks your seat, the cashier (`PricingStrategy`) calculates your bill, and a lock on each seat ensures two cars aren't given ticket `B-12` at the same second. | Airport and mall smart-parking platforms (Park+, Fastag lots) swap peak-hour pricing and EV-slot routing dynamically without changing core gate hardware code. |
| **Q2. How do you design a Multi-Elevator Dispatch System?** | Elevators act like a city bus going uptown — instead of turning around for every passenger yelling across the street, it finishes picking up everyone going the same way first, then reverses smoothly. | Modern skyscrapers and hospitals use SCAN/LOOK + destination-dispatch elevators (you pick your floor in the lobby) to cut peak rush-hour wait times by 30–50%. |

## 02. LLD Case Studies: Splitwise & BookMyShow Seat Booking

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How do you model Splitwise expense splitting and debt simplification?** | Instead of Alice paying Bob, Bob paying Carol, and Carol paying Alice, Splitwise acts like a smart treasurer who cancels overlapping IOUs so the fewest people transfer money! | Group expense apps (Splitwise, Google Pay groups) and B2B inter-bank clearinghouses (net settlement) use exact `BigDecimal` math + net balance simplification daily. |
| **Q2. How do you prevent double-booking seats in BookMyShow?** | Seat booking works like holding a concert ticket in a checkout basket with a 10-minute sand timer — nobody else can grab it while you pay, and if you walk away, the timer automatically puts it back on the shelf. | BookMyShow, IRCTC Tatkal, and airline reservation engines combine Redis TTL seat holds with DB `@Version` constraints so zero seats are ever double-sold during flash launches. |

## 03. LLD Case Studies: Rate Limiter, In-Memory File System & Notification Engine

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How do you design a pluggable In-Process Rate Limiter in Java?** | Think of a bouncer at a club holding a separate clicker per VIP group — locking only that group's counter keeps everyone else moving smoothly instead of freezing the whole line. | API gateways (Kong, Stripe, Razorpay) apply per-API-key rate limiters to stop runaway retry scripts from taking down backend databases. |
| **Q2. How do you design an In-Memory File System (Composite Pattern)?** | Your computer treats folders and files uniformly when checking size — right-clicking a folder sums everything inside it recursively, just like weighing a suitcase sums all smaller pouches inside. | Cloud drives (Google Drive, S3 prefix browsers), Linux VFS, and IDE project trees all use Composite + Trie-style path lookups. |
| **Q3. How do you design an extensible Notification Engine (Email, SMS, Push, Slack)?** | A notification engine works like a postal sorting hub — one desk accepts every message, checks *"Did this user mute SMS?"*, picks the right courier truck (Email, Push, WhatsApp), and keeps retrying if a road is blocked. | Uber, Swiggy, and banking apps dispatch OTPs (high-priority queue) separately from marketing promos (low-priority queue) so ads never delay a login OTP. |
