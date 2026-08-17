# Collections Framework

## The one idea to remember

Java Collections are **standard data structures with a shared API**.

Pick the interface by **what you need** (ordered list, unique set, key→value map, queue), then pick the **implementation** by performance and extra behavior (hash vs tree, concurrent vs not).

```
Iterable
 └── Collection
      ├── List      (index, duplicates OK)
      ├── Set       (no duplicates)
      └── Queue     (offer / poll; includes Deque)
 Map                (not a Collection; keys unique)
```

`Map` is in the framework but does **not** extend `Collection`.

## List — ordered, index, duplicates allowed

| Type | Backing | get(i) | add at end | add/remove at front | Notes |
|------|---------|--------|------------|---------------------|-------|
| `ArrayList` | resizable array | O(1) | amortized O(1) | O(n) | **Default list** |
| `LinkedList` | doubly linked nodes | O(n) | O(1) at ends | O(1) at ends | Also a `Deque`; rarely better than ArrayList |
| `Vector` | array + synchronized | O(1) | amortized O(1) | O(n) | Legacy; prefer `ArrayList` or concurrent lists |
| `Stack` | extends Vector | | | | Legacy; prefer `Deque` (`ArrayDeque`) |

```java
List<String> list = new ArrayList<>();
list.add("a");
list.add(0, "b");       // shift — O(n)
String s = list.get(1); // O(1)
list.removeIf(x -> x.isEmpty());
```

**When LinkedList?** Almost never for random access. Maybe if you already hold a `ListIterator` and splice a lot. For a queue/stack, use `ArrayDeque`, not `LinkedList`.

## Set — unique elements

Equality is `equals` + `hashCode` (hash sets) or `compareTo` / `Comparator` (sorted sets). **These can disagree** — a bug if you mix them.

| Type | Order | Lookup | Null | Notes |
|------|-------|--------|------|-------|
| `HashSet` | none | avg O(1) | one null | **Default set** |
| `LinkedHashSet` | insertion order | avg O(1) | one null | Unique + stable order |
| `TreeSet` | sorted | O(log n) | no null (typically) | Navigable: `ceiling`, `first` |
| `EnumSet` | enum declaration | very fast | no | Only for enums |

```java
Set<Integer> seen = new HashSet<>();
seen.add(1);
seen.add(1);            // ignored
boolean has = seen.contains(1);
```

## Queue / Deque

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);          // add first
stack.pop();            // remove first

Deque<Integer> queue = new ArrayDeque<>();
queue.offerLast(1);     // enqueue
queue.pollFirst();      // dequeue
```

`PriorityQueue` is a **heap**: offer/poll O(log n), peek O(1). Not fully sorted if you iterate.

`ArrayDeque` is the default for stack and queue. Avoid `Stack` and avoid `LinkedList` unless you have a reason.

## Map — key to value

| Type | Keys ordered | get/put | Null key | Notes |
|------|--------------|---------|----------|-------|
| `HashMap` | no | avg O(1) | one null key | **Default map** |
| `LinkedHashMap` | insert (or access order) | avg O(1) | one null | LRU cache via access-order + `removeEldestEntry` |
| `TreeMap` | sorted keys | O(log n) | no null key | `NavigableMap` |
| `Hashtable` | no | avg O(1) | no nulls | Legacy synchronized |
| `ConcurrentHashMap` | no | avg O(1) | no nulls | Multi-thread |
| `EnumMap` | enum order | fast | | Enum keys only |
| `IdentityHashMap` | no | | | `==` not `equals` — rare |

```java
Map<String, Integer> freq = new HashMap<>();
freq.merge("a", 1, Integer::sum);   // count
for (var e : freq.entrySet()) {
    // e.getKey(), e.getValue()
}
```

**HashMap contract:** if you use a custom key class, override **both** `equals` and `hashCode`. Mutable keys that change fields used in equals/hashCode **break** the map.

## equals and hashCode (set/map keys)

```java
public int hashCode() { return Objects.hash(id); }
public boolean equals(Object o) {
    return o instanceof User u && id.equals(u.id);
}
```

- Equal objects → **must** have the same hashCode.
- Same hashCode → may still be unequal (collision).
- `HashSet` is a `HashMap` with a dummy value.

## Iteration and fail-fast

Most non-concurrent collections throw `ConcurrentModificationException` if you **structurally change** the collection while using an iterator / for-each (same thread also counts).

```java
// Bad
for (String s : list) {
    if (s.isEmpty()) list.remove(s);
}

// Good
list.removeIf(String::isEmpty);
// or iterator.remove()
```

`ConcurrentHashMap` iterators are weakly consistent (no CME for that reason).

## Generics and diamond

```java
List<String> names = new ArrayList<>();  // diamond
Map<String, List<Integer>> m = new HashMap<>();
```

Do not use raw `List` without type — you lose compile-time checks.

## Unmodifiable / immutable views

```java
List<String> copy = List.of("a", "b");           // immutable, no nulls (Java 9+)
List<String> copy2 = List.copyOf(other);         // unmodifiable copy
List<String> wrap = Collections.unmodifiableList(live); // view; live still mutates
```

## Which one do I pick? (decision tree)

1. **Key → value?** Map. Need order of keys sorted → `TreeMap`. Need insertion order → `LinkedHashMap`. Threads sharing the map → `ConcurrentHashMap`. Else `HashMap`.
2. **Unique values?** Set. Same order story: `HashSet` / `LinkedHashSet` / `TreeSet`.
3. **Sequence with index?** `ArrayList`.
4. **Stack or queue?** `ArrayDeque`. Need priorities → `PriorityQueue`.
5. **Count frequency?** `HashMap` or `int[256]` / `int[26]` for small alphabets.

## Complexity cheat sheet (n = size)

| | get by index | search | insert end | insert middle |
|---|--------------|--------|------------|---------------|
| ArrayList | O(1) | O(n) | amort. O(1) | O(n) |
| LinkedList | O(n) | O(n) | O(1) at ends | O(1) if you have the node |
| HashSet / HashMap | n/a / O(1) avg by key | O(1) avg | O(1) avg | n/a |
| TreeSet / TreeMap | n/a / O(log n) | O(log n) | O(log n) | n/a |

## Interview answers that score well

1. **ArrayList vs LinkedList:** ArrayList for almost everything; contiguous array, cache-friendly, O(1) get. LinkedList O(n) get; extra node objects.
2. **HashMap vs TreeMap:** HashMap faster unordered; TreeMap sorted keys, O(log n), no null keys.
3. **HashMap internals (enough):** array of buckets, hash, collisions via list then treeify (Java 8+) when a bucket is long.
4. **Why override both equals and hashCode?** Hash buckets use hashCode; equals confirms identity of the key.
5. **fail-fast vs fail-safe:** fail-fast iterators detect concurrent structural change (best effort). Copy-on-write and concurrent maps are different models.

## Pitfalls

- Using `LinkedList` as a List with `get(i)` in a loop → accidental O(n²).
- `TreeSet` of objects that are `equals` but `compareTo` returns 0 inconsistently — set will drop items.
- `IdentityHashMap` / `enum` maps used by mistake.
- Iterating `HashMap` — order is **not** insertion order (unless LinkedHashMap).
- `Collections.sort(list)` vs `list.sort(comparator)` — both O(n log n); in-place on the list.
