# 40. Tricky Java Spot-the-Bug & Rapid-Fire Interview Challenges

> **Navigation**: [Master Index](../README.md) | [Previous: Agentic AI & Gen AI Engineering](../ai-engineering/39_Agentic_AI_and_GenAI_Engineering.md) | [Next: Quick Revision Checklist](../37_Quick_Revision_Checklist.md)

---

## 📌 Chapter Overview
High-engagement **"Spot the Bug in 10 Seconds"** and tricky output-prediction challenges frequently asked in **Java & Spring Boot coding rounds** — ideal for interactive quiz videos, rapid-fire Q&A sessions, and avoiding silent production bugs.

---

## 1. Wrapper Caching Trap (`==` vs `.equals()`)

### Q1. What does this print, and why do developers get fooled?
**Answer:**
It prints **`true`** then **`false`**! `Integer.valueOf()` caches values only between **`-128` and `127`** (configurable upper bound via `-XX:AutoBoxCacheMax`).

```java
Integer a = 100, b = 100;
Integer x = 200, y = 200;

System.out.println(a == b);      // true  (same cached instance)
System.out.println(x == y);      // false (two distinct heap objects!)
System.out.println(x.equals(y)); // true  (always compare values!)
```

> [!TIP]
> **Spot-the-Bug Rule**: Never use `==` to compare boxed wrappers (`Integer`, `Long`, `Short`, `Boolean`). Always use `.equals()` or `Objects.equals()`.

> **💡 Simple Explanation:** Java pre-packages small numbers like a giant vending machine pre-stocks coins from -128 to 127 so they share the exact same physical coin, but larger numbers are minted as brand new separate coins every time.
>
> **🌍 Real-World Use Case:** When an e-commerce checkout app compares customer loyalty IDs using `==`, it accidentally fails for high-value IDs because they point to different memory addresses.

---

## 2. Mutable Keys Inside `HashMap`

### Q2. Why does `map.get(user)` return `null` even though we just inserted `user`?
**Answer:**
Mutating a field used inside `hashCode()` **after inserting into a `HashMap`** changes its bucket hash — so `get()` searches the **wrong bucket** and silently loses the entry!

```java
UserKey key = new UserKey("alice");
Map<UserKey, String> map = new HashMap<>();
map.put(key, "ADMIN");

key.setName("bob"); // BUG: mutates hashCode()!
System.out.println(map.get(key)); // null! Entry is orphaned!
```

> [!TIP]
> Always use **immutable Java `record`s** or `String`/`UUID` as `HashMap` and `HashSet` keys.

> **💡 Simple Explanation:** Imagine filing a folder in a filing cabinet based on a person's name, but then changing their name with a magic marker while it is inside, making it impossible to find when you look in that drawer again.
>
> **🌍 Real-World Use Case:** A user profile caching system in a banking app loses track of user permissions because the underlying key object was modified after being stored.

---

## 3. `Optional.orElse()` Eager Evaluation Trap

### Q3. Why does `fetchFromDatabase()` still run even when the `Optional` already has a value?
**Answer:**
`Optional.orElse(T)` **always evaluates its argument eagerly** in Java before checking if the `Optional` is empty! Use **`orElseGet(Supplier)`** for lazy execution.

```java
Optional<String> cached = Optional.of("HIT");

// BUG: Always calls expensive DB query even on cache HIT!
String v1 = cached.orElse(fetchFromDatabase());

// FIX: Supplier executes ONLY when Optional is empty!
String v2 = cached.orElseGet(() -> fetchFromDatabase());
```

> [!TIP]
> Use `orElse(constant)` only for cheap constants/literals — use `orElseGet(...)` for any method call, allocation, or I/O!

> **💡 Simple Explanation:** It is like ordering extra sauce at a restaurant and the waiter hands you a bottle while also running back to the kitchen to cook a fresh batch just in case, even though you already held a full bottle in your hand.
>
> **🌍 Real-World Use Case:** An expensive database call runs every single time a user loads their dashboard, even though the data was already successfully fetched from the Redis cache.

---

## 4. `finally` Block Silently Swallowing Exceptions

### Q4. What happens when both `try` and `finally` interact like this?
**Answer:**
It returns **`"from-finally"`** and **completely erases the `RuntimeException`!** A `return` inside `finally` overrides both return values and thrown exceptions from `try`/`catch`.

```java
public String tricky() {
    try {
        throw new RuntimeException("DB crashed!");
    } finally {
        return "from-finally"; // BUG: swallows the exception!
    }
}
```

> [!TIP]
> Never `return`, `break`, or `throw` inside a `finally` block — prefer **`try-with-resources`** for deterministic cleanup without masking root exceptions.

> **💡 Simple Explanation:** It is like a child dropping a fragile plate in the kitchen and shouting an apology, but the parent loudly yelling over them to just eat dinner, completely silencing the original accident.
>
> **🌍 Real-World Use Case:** A backend API swallows a critical database crash error during cleanup, causing the client to receive a fake success message instead of alerting the operations team.

---

## 5. `Arrays.asList()` vs `List.of()` Immutability Trap

### Q5. Which line throws `UnsupportedOperationException` and which throws `NullPointerException`?
**Answer:**
`Arrays.asList()` returns a **fixed-size list backed by the array** (`set()` works, `add()` fails, `null` allowed). `List.of()` is **truly immutable** (no `set`, no `add`, **no `null`!**).

```java
List<String> fixed = Arrays.asList("A", null);
fixed.set(0, "Z");     // OK (mutates backing array!)
fixed.add("C");        // UnsupportedOperationException!

List<String> imm = List.of("A", null); // NullPointerException!
```

> [!TIP]
> Classic Spring DTO trap: deserializing JSON with `null` fields works into `ArrayList`, crashes immediately if passed to `List.of(...)`!

> **💡 Simple Explanation:** One list is like a rented house where you can rearrange the furniture but not build extra rooms, while the other is a glass display case welded shut that immediately shatters if you try to put an empty box inside.
>
> **🌍 Real-World Use Case:** A Spring Boot microservice crashes during JSON deserialization because it attempts to insert null fields into a strictly modern immutable Java collection.

---

## 6. `ConcurrentModificationException` in Enhanced `for` Loop

### Q6. Why does removing inside a `for-each` loop crash, and what are the clean fixes?
**Answer:**
Enhanced `for` loops use an `Iterator` internally. Calling `list.remove(x)` directly updates `modCount` without updating the iterator's `expectedModCount`, triggering a fail-fast `ConcurrentModificationException`.

```java
List<String> items = new ArrayList<>(List.of("a", "b", "c"));

// BUG: throws ConcurrentModificationException
for (String s : items) {
    if (s.equals("b")) items.remove(s);
}

// FIX: clean, fast, single-pass O(N) removal
items.removeIf(s -> s.equals("b"));
```

> [!TIP]
> `removeIf()` is also faster than calling `Iterator.remove()` in a loop on `ArrayList` because it shifts remaining elements only once!

> **💡 Simple Explanation:** It is like trying to erase names from a attendance sheet while the teacher is actively walking down the aisle calling out names, which instantly confuses the teacher and stops the class.
>
> **🌍 Real-World Use Case:** An active e-commerce shopping cart cleanup job crashes with a concurrent modification error while filtering out expired discount items.

---

## 7. Spring `@Transactional` Checked Exception Gotcha

### Q7. Why didn't this database insert roll back when `IOException` was thrown?
**Answer:**
By default, Spring's `@Transactional` rolls back **only on unchecked exceptions** (`RuntimeException` and `Error`). Checked exceptions like `IOException` **commit the transaction** unless you explicitly declare `rollbackFor`.

```java
// BUG: commits partial write when IOException is thrown!
@Transactional
public void importOrder(Order o) throws IOException {
    repo.save(o);
    throw new IOException("Disk full");
}

// FIX: explicitly roll back on checked exceptions too
@Transactional(rollbackFor = Exception.class)
public void importOrderSafe(Order o) throws IOException { ... }
```

> [!TIP]
> Remember the second half of this trap: calling a `@Transactional` method via `this.method()` **bypasses the Spring AOP proxy** completely!

> **💡 Simple Explanation:** Think of a safety net that automatically catches you only if you trip and fall backward, but if you step into a slippery puddle, it lets you hit the ground. Spring's transaction manager treats normal runtime errors as the safety net, but lets checked exceptions slip right through unless you explicitly tell it to catch everything.
>
> **🌍 Real-World Use Case:** When a food delivery app tries to save an order to the database but a network cable disconnects, you want the payment and order records to completely undo themselves rather than leaving half-saved messy data.

---

## 8. String Concatenation Inside Loops (`O(N^2)` Memory Allocation)

### Q8. What makes this seemingly innocent loop slow under heavy traffic?
**Answer:**
Because `String` is **immutable**, `result += part` allocates a brand-new `String` (and copies all previous characters!) on every iteration — turning a linear loop into **$O(N^2)$ time and GC garbage**!

```java
// BUG: O(N^2) copies & heavy Young Gen GC pressure
String out = "";
for (String part : parts) {
    out += part;
}

// FIX: O(N) single mutable buffer
StringBuilder sb = new StringBuilder();
for (String part : parts) {
    sb.append(part);
}
String fast = sb.toString();
```

> [!TIP]
> Single-line concatenation (`a + b + c`) is optimized by `javac` with `StringConcatFactory` (`invokedynamic`) — the trap specifically hits **dynamic loops**.

---

> **💡 Simple Explanation:** Imagine packing a moving box by ripping it open and making a brand-new, larger box every single time you add just one new spoon. Using string concatenation inside a loop creates thousands of temporary copies of text, wasting time and cluttering memory.
>
> **🌍 Real-World Use Case:** When generating a massive invoice PDF or building a giant JSON response for millions of e-commerce shoppers, using the wrong string builder causes sudden app slowdowns and high server CPU usage.

> **Next Chapter**: [37 Quick Revision Checklist & Interview Cheat Sheet](../37_Quick_Revision_Checklist.md)
