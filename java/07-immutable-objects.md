# Immutable objects

## Definition

An object is **immutable** if its visible state **cannot change** after construction. No setter that mutates fields, no leaked mutable internals, no way for another thread to see a different state of the **same** instance.

`String`, `Integer`, `LocalDate`, and well-written value objects are immutable. `StringBuilder`, `Date` (legacy), `ArrayList` are mutable.

## Why immutability matters

1. **Thread safety without locks** — after publication, all threads see the same state.
2. **Safe as HashMap / HashSet keys** — `hashCode` never changes, so the bucket stays valid.
3. **Caching and reuse** — string pool, `Integer` cache, interned values.
4. **Reasoning** — if you hold a reference, it will not surprise you later.
5. **Security** — class names, file paths, network addresses as `String` cannot be swapped under you.

## How String is immutable (Java)

- `String` stores characters in a private array (implementation detail; later Java uses compact strings).
- No public method writes into that array.
- `concat` / `replace` / `toUpperCase` allocate a **new** `String`.
- `final` class — you cannot subclass and add setters.

`final` on the **class** prevents subclassing. `final` on **fields** prevents reassigning the reference. Together they help, but they are not the whole story (see leaking arrays below).

## How to write an immutable class

```java
public final class Money {
    private final long cents;
    private final String currency; // String is already immutable

    public Money(long cents, String currency) {
        this.cents = cents;
        this.currency = Objects.requireNonNull(currency);
    }

    public long cents() { return cents; }
    public String currency() { return currency; }

    public Money plus(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch");
        }
        return new Money(this.cents + other.cents, this.currency); // new instance
    }
}
```

Rules:

1. `final` class (or private constructors + factory, no subclasses).
2. All fields `private final`.
3. No setters.
4. If a field is a **mutable** type (`Date`, array, `List`), **defensive copy** on the way in and on the way out.
5. Methods that "change" something return a **new** object (`plus`, `withYear`, …).

### Defensive copy (the interview detail)

```java
public final class Period {
    private final Date start; // java.util.Date is mutable — avoid in new code

    public Period(Date start) {
        this.start = new Date(start.getTime()); // copy IN
    }

    public Date start() {
        return new Date(start.getTime());       // copy OUT
    }
}
```

Without copies, the caller can `start.setTime(...)` and mutate your object. Prefer `Instant` / `LocalDate` so you do not need this.

For collections:

```java
private final List<String> items;

public Thing(List<String> items) {
    this.items = List.copyOf(items); // unmodifiable copy (Java 10+)
}

public List<String> items() {
    return items; // already unmodifiable
}
```

`Collections.unmodifiableList(items)` wraps the **same** list. If the caller still has the original mutable list, they can still mutate it. `List.copyOf` copies (and rejects nulls).

## Immutability vs `final`

| | Meaning |
|---|---------|
| `final` variable | Reference cannot be reassigned. Object it points to **can** still mutate. |
| Immutable object | Object state cannot change. |

```java
final StringBuilder sb = new StringBuilder("hi");
sb.append("!");     // allowed — sb is final, the builder is mutable
// sb = new StringBuilder();  // not allowed
```

```java
String s = "hi";
s = s + "!";        // allowed — s is not final; you rebind to a new String
```

## Common immutable types in Java

- All primitive wrappers: `Integer`, `Long`, `Boolean`, … (except they cache some values; still immutable)
- `String`
- `BigInteger`, `BigDecimal` (watch: `BigDecimal` has a mutable cousin in some APIs; the class itself is immutable)
- `java.time.*` (`LocalDate`, `Instant`, …)
- `Optional` (the Optional object does not change; the wrapped value should be immutable too)

## Records (Java 16+)

```java
public record Point(int x, int y) {}
```

Records are a compact way to write immutable data carriers: private final fields, constructor, accessors, `equals`/`hashCode`/`toString`. Nested mutable objects can still break immutability — same defensive-copy rules apply.

## Pitfalls

- Publishing a mutable array from a "immutable" class.
- Computing `hashCode` once and caching it is **correct** for immutable objects (`String` does this). Doing that on a mutable object is a HashMap bug.
- `Collections.unmodifiableList` is not a deep copy.
- `clone()` on arrays is shallow for object arrays.
