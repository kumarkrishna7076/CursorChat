# Streams API

## The one idea to remember

A **stream** is a **pipeline** over data: you describe *what* to do (`filter`, `map`, `sorted`), then a **terminal** operation actually runs it.

Streams are **not** a data structure. They do not store elements. They pull from a source (`List`, array, `Files.lines`, `IntStream.range`).

```
source → intermediate ops (lazy) → terminal op (runs the pipeline)
```

## Lazy vs eager

Intermediate operations (`filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `peek`) build the recipe. **Nothing runs** until a terminal operation (`collect`, `forEach`, `reduce`, `count`, `findFirst`, `anyMatch`, …).

```java
list.stream()
    .filter(s -> s.length() > 3)  // not run yet
    .map(String::toUpperCase)     // not run yet
    .toList();                    // NOW it runs (Java 16+); or collect(Collectors.toList())
```

This is why `filter` then `limit(1)` can stop early — the pipeline is pull-based.

**A stream can be consumed only once.** Second terminal op throws `IllegalStateException`.

## Creating streams

```java
list.stream();
list.parallelStream();
Arrays.stream(array);
Stream.of("a", "b");
Stream.empty();
IntStream.range(0, n);            // 0 .. n-1  (primitive stream)
Stream.iterate(0, i -> i + 1);    // infinite unless limit
Stream.generate(Math::random);
```

Prefer **primitive streams** (`IntStream`, `LongStream`, `DoubleStream`) when you have numbers, to avoid boxing.

## Intermediate operations you will use

| Op | Role |
|----|------|
| `filter(predicate)` | Keep matching elements |
| `map(function)` | 1 → 1 transform |
| `flatMap(function)` | 1 → 0..n, flatten (e.g. list of lists) |
| `mapToInt` / `mapToObj` | To/from primitive streams |
| `distinct()` | Unique by `equals` |
| `sorted()` / `sorted(comparator)` | Stateful — needs to see the stream |
| `limit(n)` / `skip(n)` | Size control |
| `peek(consumer)` | Debug only; do not use for real side effects |

```java
List<String> words = List.of("a", "bb", "ccc");
List<Integer> lengths = words.stream()
    .filter(w -> w.length() > 1)
    .map(String::length)
    .toList();   // [2, 3]
```

`flatMap`:

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3));
List<Integer> flat = nested.stream()
    .flatMap(List::stream)
    .toList();   // [1, 2, 3]
```

## Terminal operations

**Collect** (most important):

```java
List<String> list = stream.toList(); // unmodifiable, Java 16+
Set<String> set = stream.collect(Collectors.toSet());
Map<String, Integer> map = stream.collect(
    Collectors.toMap(s -> s, String::length));
String joined = stream.collect(Collectors.joining(", "));
```

Grouping:

```java
Map<Integer, List<String>> byLen = words.stream()
    .collect(Collectors.groupingBy(String::length));

Map<Boolean, List<String>> parts = words.stream()
    .collect(Collectors.partitioningBy(s -> s.length() > 2));
```

**Reduce / numeric:**

```java
int sum = IntStream.of(1, 2, 3).sum();
OptionalInt max = IntStream.of(1, 2, 3).max();
int product = Stream.of(2, 3, 4).reduce(1, (a, b) -> a * b);
Optional<String> longest = words.stream()
    .reduce((a, b) -> a.length() >= b.length() ? a : b);
```

**Match / find** (can short-circuit):

```java
boolean any = stream.anyMatch(s -> s.startsWith("A"));
boolean all = stream.allMatch(s -> s.length() > 0);
Optional<String> first = stream.filter(...).findFirst();
Optional<String> anyEl = stream.findAny(); // useful in parallel
```

`forEach` is terminal; order in parallel streams is not encounter order unless `forEachOrdered`.

## Optional (you will see it with streams)

`findFirst`, `reduce` without identity, `max` return `Optional` because the stream might be empty.

```java
String s = stream.findFirst().orElse("none");
int n = stream.findFirst().orElseThrow();
```

Do not call `get()` without checking — NPE/NoSuchElement risk.

## Parallel streams — use rarely

```java
list.parallelStream().map(this::slowCpuBound).toList();
```

- Can help **CPU-heavy**, **stateless**, **large** data.
- Hurts I/O, tiny lists, or anything with **shared mutable state**.
- `forEach` + mutating an `ArrayList` from parallel is a bug.
- Order-sensitive ops (`findFirst`, `limit`) are less efficient in parallel.

Default: **sequential** `stream()`.

## Stateless vs stateful

- Stateless: `map`, `filter` — each element independently.
- Stateful: `sorted`, `distinct`, `limit` — may buffer.

Side effects in `map`/`filter` (logging, mutating outer lists) make pipelines hard to reason about and break parallelism. Put side effects in a terminal `forEach` only if you must; prefer `collect`.

## Interview-style examples

**Frequency map**

```java
Map<String, Long> counts = words.stream()
    .collect(Collectors.groupingBy(w -> w, Collectors.counting()));
```

**Top / sort**

```java
List<Integer> top = nums.stream()
    .sorted(Comparator.reverseOrder())
    .limit(3)
    .toList();
```

**Avoid**

```java
// Don't mix stream with external mutable bag unless sequential and you know why
List<String> out = new ArrayList<>();
stream.forEach(out::add);  // just use collect
```

## Complexity (mental model)

A pipeline that visits each element once is **O(n)** plus the cost of each op.

- `sorted` → **O(n log n)** extra
- `distinct` on n elements → O(n) time and O(n) space (hash)
- `limit` can make it cheaper if the source is ordered and ops are short-circuiting

Streams add constant overhead vs a simple for-loop. For hot inner loops over primitives, a for-loop can be faster. For clarity over collections, streams are fine.

## Streams vs for-loop — when to use which

| Prefer stream | Prefer loop |
|---------------|-------------|
| Filter / map / collect, grouping | Early `return` with complex logic |
| Declarative transformation | Need index `i` heavily |
| One-liners that stay readable | Tight numeric / interview in-place algorithms |

You can always write a loop. Streams are for **readable transformation**, not a new algorithm family.

## Pitfalls

- Reusing a stream.
- `map` vs `flatMap` (nested lists, `Optional` flattening: `flatMap(Optional::stream)` in Java 9+).
- `Collectors.toMap` throws on **duplicate keys** unless you pass a merge function.
- Infinite streams (`iterate`, `generate`) without `limit`.
- `peek` in production logic.
- Autoboxing: `Stream<Integer>` vs `IntStream`.
- `parallelStream()` on a tiny list or with `synchronized` mutation.

## Tiny glossary

- **Source** — where elements come from
- **Intermediate** — returns another `Stream`, lazy
- **Terminal** — produces a result or side effect, consumes the stream
- **Short-circuit** — may not read the whole source (`anyMatch`, `findFirst`, `limit`)
- **Encounter order** — order of the source (lists have it; hash sets do not)
