# Java Stream API — one-page revision sheet

**Package:** `java.util.stream` (Java 8+)  
**Core types:** `Stream<T>`, `IntStream`, `LongStream`, `DoubleStream`

A stream is **not a data structure**. It is a **pipeline** that reads a source, applies operations, and produces a result. You can use a stream **only once**.

```
SOURCE  →  INTERMEDIATE ops (lazy, return Stream)  →  TERMINAL op (eager, ends the pipeline)
```

```java
List<String> names = List.of("Krishna", "Amit", "Anu", "Ram");

List<String> result = names.stream()          // SOURCE
        .filter(n -> n.startsWith("A"))       // INTERMEDIATE
        .map(String::toUpperCase)             // INTERMEDIATE
        .sorted()                             // INTERMEDIATE
        .toList();                            // TERMINAL  (Java 16+; else collect(Collectors.toList()))
// result = [AMIT, ANU]
```

---

## 0. How operations connect (always this order)

| Step | What | Returns | When it runs | Example |
|------|------|---------|--------------|---------|
| 1. Source | Create a stream from data | `Stream<T>` | Nothing yet | `list.stream()` |
| 2. Intermediate | Transform / filter / sort | another `Stream` | **Lazy** (queued, not executed) | `.filter()`, `.map()` |
| 3. Terminal | Produce a result or side effect | `List`, `long`, `Optional`, `void`, … | **Eager** — runs the whole pipeline | `.collect()`, `.count()` |

**Rules that connect everything:**

| Rule | Meaning |
|------|---------|
| One terminal only | After `collect` / `count` / `forEach`, the stream is **consumed**. Reuse throws `IllegalStateException`. |
| Intermediate = lazy | `filter`/`map` do nothing until a terminal op. |
| Short-circuit | `findFirst`, `anyMatch`, `limit` can stop early. |
| Stateless vs stateful | `filter`/`map` are stateless. `sorted`/`distinct`/`limit`/`skip` need extra memory or ordering. |
| Parallel | `.parallel()` or `.parallelStream()` — same API, extra care with order and shared mutable state. |

---

## 1. Creating a stream (sources)

| Method | How / when to use | Example |
|--------|-------------------|---------|
| `collection.stream()` | Most common. Sequential stream from `List`/`Set`. | `list.stream()` |
| `collection.parallelStream()` | Parallel from a collection. | `list.parallelStream()` |
| `Stream.of(a, b, c)` | Fixed values. | `Stream.of("a", "b")` |
| `Stream.ofNullable(x)` | Java 9. Empty stream if `x` is null, else one element. | `Stream.ofNullable(maybeNull)` |
| `Stream.empty()` | Empty pipeline. | `Stream.empty()` |
| `Stream.builder()` | Build element by element. | `Stream.<String>builder().add("a").add("b").build()` |
| `Stream.generate(supplier)` | Infinite stream of generated values. **Always pair with `limit`.** | `Stream.generate(Math::random).limit(5)` |
| `Stream.iterate(seed, f)` | Infinite: seed, f(seed), f(f(seed))… **Need `limit`.** | `Stream.iterate(1, n -> n + 1).limit(10)` |
| `Stream.iterate(seed, predicate, f)` | Java 9. Stops when predicate is false. | `Stream.iterate(1, n -> n <= 10, n -> n + 1)` |
| `Stream.concat(s1, s2)` | Join two streams. | `Stream.concat(a.stream(), b.stream())` |
| `Arrays.stream(array)` | From array. | `Arrays.stream(new int[]{1, 2, 3})` |
| `Arrays.stream(array, from, to)` | Sub-range of array. | `Arrays.stream(arr, 1, 3)` |
| `IntStream.range(start, end)` | `start` inclusive, `end` exclusive. | `IntStream.range(1, 5)` → 1,2,3,4 |
| `IntStream.rangeClosed(start, end)` | Both ends inclusive. | `IntStream.rangeClosed(1, 5)` → 1..5 |
| `IntStream.of(...)` / `LongStream.of` / `DoubleStream.of` | Primitive values (no boxing). | `IntStream.of(1, 2, 3)` |
| `Random.ints()` / `longs()` / `doubles()` | Random numbers. Limit them. | `new Random().ints(5, 1, 10)` |
| `String.chars()` | `IntStream` of Unicode code points as ints. | `"abc".chars()` |
| `String.codePoints()` | Full Unicode code points. | `"😊".codePoints()` |
| `BufferedReader.lines()` | Lines from a reader. | `reader.lines()` |
| `Files.lines(path)` | File lines. **Use try-with-resources.** | `try (Stream<String> s = Files.lines(path)) { ... }` |
| `Files.list(dir)` | Immediate children of a directory. Close the stream. | `try (Stream<Path> p = Files.list(dir)) { ... }` |
| `Files.walk(dir)` | Recursive directory tree. Close the stream. | `try (Stream<Path> p = Files.walk(dir)) { ... }` |
| `Pattern.compile(regex).splitAsStream(text)` | Split string as stream. | `Pattern.compile(",").splitAsStream("a,b,c")` |
| `optional.stream()` | Java 9. 0 or 1 element. Great inside `flatMap`. | `opt.stream()` |
| `StreamSupport.stream(spliterator, parallel)` | From a custom `Spliterator` / `Iterable`. | `StreamSupport.stream(iterable.spliterator(), false)` |
| `BitSet.stream()` | Set bit indexes as `IntStream`. | `bitSet.stream()` |
| `JarFile.stream()` / `ZipFile.stream()` | Archive entries. | `jar.stream()` |

**Connected example — several sources:**

```java
Stream<String> fromList = List.of("a", "b").stream();
Stream<String> fromValues = Stream.of("c", "d");
Stream<String> fromFile; // Files.lines(Path.of("data.txt"))  // close it!

Stream<String> all = Stream.concat(fromList, fromValues);
```

---

## 2. Intermediate operations (return another Stream)

These **never run alone**. Chain them, then add a terminal op.

### 2.1 Filter / slice

| Method | Signature idea | Use when | Example |
|--------|----------------|----------|---------|
| `filter` | `filter(Predicate<T>)` | Keep elements that match. | `.filter(x -> x > 10)` |
| `distinct` | `distinct()` | Unique elements (`equals`/`hashCode`). | `.distinct()` |
| `limit` | `limit(n)` | First `n` elements. Short-circuits. | `.limit(5)` |
| `skip` | `skip(n)` | Drop first `n`. | `.skip(2)` |
| `takeWhile` | Java 9. Keep **while** predicate is true, then stop. Ordered prefix. | Sorted data: take until condition fails. | `.takeWhile(n -> n < 10)` |
| `dropWhile` | Java 9. Drop while true, then keep the rest. | Skip a header prefix. | `.dropWhile(s -> s.isBlank())` |

```java
List.of(1, 2, 3, 4, 5, 1, 2).stream()
        .filter(n -> n % 2 == 0)
        .distinct()
        .skip(1)
        .limit(2)
        .toList();
// even → 2,4,2 → distinct 2,4 → skip 1 → 4 → limit 2 → [4]
```

`takeWhile` vs `filter`:

```java
List<Integer> nums = List.of(1, 2, 3, 10, 4, 5);

nums.stream().filter(n -> n < 10).toList();     // [1, 2, 3, 4, 5]  — checks ALL
nums.stream().takeWhile(n -> n < 10).toList();  // [1, 2, 3]        — stops at 10
```

### 2.2 Map (1 → 1 transform)

| Method | Input → output | Use when | Example |
|--------|----------------|----------|---------|
| `map` | `T` → `R` | Convert each element. | `.map(String::toUpperCase)` |
| `mapToInt` | `T` → `int` | Avoid boxing; then use `sum()`, `average()`. | `.mapToInt(String::length)` |
| `mapToLong` | `T` → `long` | Same for long. | `.mapToLong(User::getId)` |
| `mapToDouble` | `T` → `double` | Same for double. | `.mapToDouble(Product::getPrice)` |
| `mapToObj` | primitive → `T` | Box primitive stream back to objects. | `intStream.mapToObj(i -> "id-" + i)` |
| `boxed` | `int`/`long`/`double` → `Integer`/`Long`/`Double` | Need `Stream<Integer>` for collectors. | `IntStream.range(1, 4).boxed()` |
| `asLongStream` | `IntStream` → `LongStream` | Widen ints. | `intStream.asLongStream()` |
| `asDoubleStream` | `IntStream`/`LongStream` → `DoubleStream` | Widen to double. | `intStream.asDoubleStream()` |

```java
int totalChars = List.of("hi", "java").stream()
        .mapToInt(String::length)   // IntStream, not Stream<Integer>
        .sum();                     // 6
```

### 2.3 FlatMap (1 → 0..N, then flatten)

| Method | Use when | Example |
|--------|----------|---------|
| `flatMap` | Each element produces a **stream** (list of lists, Optional, nested). | `.flatMap(list -> list.stream())` |
| `flatMapToInt` / `ToLong` / `ToDouble` | Nested data that should become primitives. | `.flatMapToInt(a -> Arrays.stream(a))` |
| `mapMulti` | Java 16. Push 0..N results via a consumer (often faster than `flatMap`). | `.mapMulti((s, sink) -> { if (s != null) sink.accept(s); })` |

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4));

List<Integer> flat = nested.stream()
        .flatMap(List::stream)      // Stream<List<Integer>> → Stream<Integer>
        .toList();                  // [1, 2, 3, 4]

// Optional connection (Java 9+):
Stream<String> emails = users.stream()
        .flatMap(u -> u.getEmail().stream());  // Optional<String>.stream()
```

**map vs flatMap (the connection you must remember):**

| | `map` | `flatMap` |
|--|-------|-----------|
| Shape | 1 in → 1 out | 1 in → stream of 0..N, then flatten |
| Typical return | `Stream<List<T>>` if you mapped to a list | `Stream<T>` |
| Use | Change type of each item | Unwrap lists / optionals / arrays |

### 2.4 Sort / inspect

| Method | Use when | Example |
|--------|----------|---------|
| `sorted()` | Natural order (`Comparable`). | `.sorted()` |
| `sorted(comparator)` | Custom order. | `.sorted(Comparator.comparing(User::getAge).reversed())` |
| `peek` | Debug / side effect **between** ops. Do not use for business logic. | `.peek(System.out::println)` |
| `unordered()` | Relax encounter order (helps some parallel ops). | `.unordered().distinct()` |

```java
list.stream()
        .filter(s -> s.length() > 3)
        .peek(s -> System.out.println("after filter: " + s))
        .map(String::toUpperCase)
        .sorted()
        .toList();
```

---

## 3. Terminal operations (end the pipeline)

Exactly **one** of these at the end.

### 3.1 Collect into a structure (most used)

| Method | Returns | Use when | Example |
|--------|---------|----------|---------|
| `collect(collector)` | Whatever the collector builds | Lists, maps, strings, grouping. | `.collect(Collectors.toList())` |
| `toList()` | Unmodifiable `List` | Java 16+. Short form of collect-to-list. | `.toList()` |
| `toArray()` | `Object[]` | Need an array. | `.toArray()` |
| `toArray(IntFunction)` | `T[]` | Typed array. | `.toArray(String[]::new)` |

```java
String[] arr = names.stream().toArray(String[]::new);
List<String> copy = names.stream().collect(Collectors.toList()); // mutable
List<String> unmod = names.stream().toList();                    // Java 16+, unmodifiable
```

### 3.2 Reduce (fold to one value)

| Method | Returns | Use when | Example |
|--------|---------|----------|---------|
| `reduce(identity, accumulator)` | `T` | Sum/concat with a starting value. | `.reduce(0, Integer::sum)` |
| `reduce(accumulator)` | `Optional<T>` | No identity; empty stream → empty Optional. | `.reduce(Integer::max)` |
| `reduce(identity, accumulator, combiner)` | `U` | Parallel-safe reduce with different result type. | `.reduce(0, (acc, s) -> acc + s.length(), Integer::sum)` |
| `count` | `long` | How many elements remain. | `.filter(...).count()` |
| `min(comparator)` | `Optional<T>` | Smallest. | `.min(Comparator.naturalOrder())` |
| `max(comparator)` | `Optional<T>` | Largest. | `.max(Comparator.comparing(String::length))` |

```java
int sum = Stream.of(1, 2, 3).reduce(0, Integer::sum);          // 6
Optional<Integer> max = Stream.of(1, 2, 3).reduce(Integer::max); // Optional[3]
Optional<Integer> emptyMax = Stream.<Integer>empty().reduce(Integer::max); // empty
```

**Primitive shortcuts (after `mapToInt` etc.):**

| Method | On | Returns |
|--------|-----|---------|
| `sum()` | Int/Long/DoubleStream | `int`/`long`/`double` |
| `average()` | same | `OptionalDouble` |
| `min()` / `max()` | same | `OptionalInt` / `OptionalLong` / `OptionalDouble` |
| `summaryStatistics()` | same | count, sum, min, max, average in one object |

```java
IntSummaryStatistics stats = employees.stream()
        .mapToInt(Employee::getSalary)
        .summaryStatistics();
// stats.getCount(), getSum(), getMin(), getMax(), getAverage()
```

### 3.3 Match / find (short-circuit)

| Method | Returns | Stops early? | Use when | Example |
|--------|---------|--------------|----------|---------|
| `anyMatch(p)` | `boolean` | Yes, on first true | Exists? | `.anyMatch(n -> n < 0)` |
| `allMatch(p)` | `boolean` | Yes, on first false | Every element? Empty stream → **true** | `.allMatch(n -> n > 0)` |
| `noneMatch(p)` | `boolean` | Yes, on first true | No element matches? Empty → **true** | `.noneMatch(String::isBlank)` |
| `findFirst()` | `Optional<T>` | Yes | First in encounter order | `.findFirst()` |
| `findAny()` | `Optional<T>` | Yes | Any element; better in **parallel** | `.parallel().findAny()` |

```java
boolean hasAdult = people.stream().anyMatch(p -> p.getAge() >= 18);
Optional<Person> firstAdult = people.stream()
        .filter(p -> p.getAge() >= 18)
        .findFirst();
```

### 3.4 Side effects / iteration

| Method | Returns | Use when | Example |
|--------|---------|----------|---------|
| `forEach(action)` | `void` | Print / side effect. Order **not** guaranteed in parallel. | `.forEach(System.out::println)` |
| `forEachOrdered(action)` | `void` | Same, but keeps encounter order even in parallel (slower). | `.parallel().forEachOrdered(System.out::println)` |
| `iterator()` | `Iterator<T>` | Need an iterator. | rarely used |
| `spliterator()` | `Spliterator<T>` | Low-level splitting. | rarely used |

Prefer `collect` / `toList` over `forEach` + adding to a list (especially in parallel).

---

## 4. Collectors — the real “stream API toolkit”

Import: `import static java.util.stream.Collectors.*;`  
Used as: `.collect(Collectors.xxx(...))`

### 4.1 To collections / maps

| Collector | Result | How to use | Example |
|-----------|--------|------------|---------|
| `toList()` | `List` (mutable) | Default list. | `.collect(toList())` |
| `toSet()` | `Set` | Unique. | `.collect(toSet())` |
| `toCollection(Supplier)` | Your collection type | `LinkedList`, `TreeSet`. | `.collect(toCollection(TreeSet::new))` |
| `toUnmodifiableList()` | Java 10. Immutable list. | Share safely. | `.collect(toUnmodifiableList())` |
| `toUnmodifiableSet()` | Java 10. Immutable set. | | `.collect(toUnmodifiableSet())` |
| `toMap(keyFn, valFn)` | `Map<K,V>` | Unique keys required (else exception). | `.collect(toMap(User::getId, User::getName))` |
| `toMap(keyFn, valFn, mergeFn)` | `Map` | Duplicate keys: keep one / combine. | `.collect(toMap(User::getName, u -> u, (a, b) -> a))` |
| `toMap(..., mergeFn, mapSupplier)` | Specific map | `LinkedHashMap`, `TreeMap`. | `.collect(toMap(k, v, (a,b)->a, TreeMap::new))` |
| `toUnmodifiableMap(...)` | Java 10. Immutable map. | | |
| `toConcurrentMap(...)` | Concurrent map | Parallel grouping-like maps. | |

```java
Map<Integer, String> idToName = users.stream()
        .collect(Collectors.toMap(User::getId, User::getName));

Map<String, Integer> wordCount = words.stream()
        .collect(Collectors.toMap(w -> w, w -> 1, Integer::sum));
```

### 4.2 Strings and numbers

| Collector | Result | Example |
|-----------|--------|---------|
| `joining()` | Concatenate `CharSequence`s | `stream.collect(joining())` → `"abc"` |
| `joining(delimiter)` | CSV-style | `joining(", ")` → `"a, b, c"` |
| `joining(delim, prefix, suffix)` | `"[a, b, c]"` | `joining(", ", "[", "]")` |
| `counting()` | `Long` | `.collect(counting())` same idea as `.count()` |
| `summingInt/Long/Double(fn)` | number | `.collect(summingInt(Order::getQty))` |
| `averagingInt/Long/Double(fn)` | `Double` | `.collect(averagingInt(Person::getAge))` |
| `summarizingInt/Long/Double(fn)` | `*SummaryStatistics` | count+sum+min+max+avg |
| `reducing(...)` | Same idea as `reduce`, as a collector | used as a **downstream** collector |
| `minBy(comparator)` | `Optional<T>` | `.collect(minBy(comparing(Person::getAge)))` |
| `maxBy(comparator)` | `Optional<T>` | |

```java
String csv = List.of("a", "b", "c").stream()
        .collect(Collectors.joining(", ", "[", "]")); // [a, b, c]
```

### 4.3 Grouping / partitioning (interview gold)

| Collector | Result | Use when | Example |
|-----------|--------|----------|---------|
| `groupingBy(classifier)` | `Map<K, List<T>>` | Group by a key. | `groupingBy(Person::getCity)` |
| `groupingBy(classifier, downstream)` | `Map<K, D>` | Group then count/sum/set. | `groupingBy(Person::getCity, counting())` |
| `groupingBy(classifier, mapFactory, downstream)` | Custom map | `TreeMap`, insertion order. | `groupingBy(fn, TreeMap::new, toList())` |
| `groupingByConcurrent(...)` | Concurrent map | Parallel grouping. | |
| `partitioningBy(predicate)` | `Map<Boolean, List<T>>` | Split true/false. | `partitioningBy(p -> p.getAge() >= 18)` |
| `partitioningBy(predicate, downstream)` | `Map<Boolean, D>` | Partition then count. | `partitioningBy(p -> p.isActive(), counting())` |

```java
Map<String, List<Employee>> byDept = emp.stream()
        .collect(Collectors.groupingBy(Employee::getDept));

Map<String, Long> countByDept = emp.stream()
        .collect(Collectors.groupingBy(Employee::getDept, Collectors.counting()));

Map<String, Double> avgSalaryByDept = emp.stream()
        .collect(Collectors.groupingBy(
                Employee::getDept,
                Collectors.averagingInt(Employee::getSalary)));

Map<Boolean, List<Employee>> adults = emp.stream()
        .collect(Collectors.partitioningBy(e -> e.getAge() >= 18));
```

### 4.4 Downstream adapters (compose collectors)

These sit **inside** `groupingBy` / `partitioningBy` / `collectingAndThen`.

| Collector | What it does | Connected example |
|-----------|--------------|-------------------|
| `mapping(fn, downstream)` | Map each element before collecting | `groupingBy(Person::getCity, mapping(Person::getName, toList()))` |
| `flatMapping(fn, downstream)` | Java 9. Flat-map then collect | `groupingBy(Order::getId, flatMapping(o -> o.getItems().stream(), toSet()))` |
| `filtering(predicate, downstream)` | Java 9. Filter inside a group | `groupingBy(Person::getCity, filtering(p -> p.getAge() > 18, toList()))` |
| `collectingAndThen(downstream, finisher)` | Collect, then convert | `collectingAndThen(toList(), List::copyOf)` |
| `teeing(c1, c2, merger)` | Java 12. Run **two** collectors, merge | `teeing(counting(), averagingInt(Person::getAge), Stats::new)` |

```java
Map<String, List<String>> namesByCity = people.stream()
        .collect(Collectors.groupingBy(
                Person::getCity,
                Collectors.mapping(Person::getName, Collectors.toList())));

// collectingAndThen: list → unmodifiable / first element / custom type
List<String> frozen = names.stream()
        .collect(Collectors.collectingAndThen(
                Collectors.toList(),
                Collections::unmodifiableList));

record MinMax(int min, int max) {}
MinMax mm = IntStream.of(3, 1, 9, 4).boxed()
        .collect(Collectors.teeing(
                Collectors.minBy(Integer::compareTo),
                Collectors.maxBy(Integer::compareTo),
                (min, max) -> new MinMax(min.orElseThrow(), max.orElseThrow())));
```

---

## 5. Optional — how it plugs into streams

Terminal ops `findFirst`, `findAny`, `min`, `max`, `reduce` (no identity) return `Optional<T>`.

| Method | Use | Example |
|--------|-----|---------|
| `isPresent()` / `isEmpty()` | Check (prefer `ifPresent` / `orElse`) | `opt.isPresent()` |
| `ifPresent(consumer)` | Run if value exists | `opt.ifPresent(System.out::println)` |
| `ifPresentOrElse(consumer, runnable)` | Java 9. Value or empty action | `opt.ifPresentOrElse(System.out::println, () -> System.out.println("none"))` |
| `orElse(default)` | Fallback value | `opt.orElse("N/A")` |
| `orElseGet(supplier)` | Lazy fallback | `opt.orElseGet(() -> loadDefault())` |
| `orElseThrow()` | Throw if empty | `opt.orElseThrow()` |
| `orElseThrow(supplier)` | Custom exception | `opt.orElseThrow(() -> new NoSuchElementException())` |
| `map(fn)` | Transform if present | `opt.map(String::toUpperCase)` |
| `flatMap(fn)` | Unwrap nested Optional | `opt.flatMap(User::getEmail)` |
| `filter(predicate)` | Keep only if matches | `opt.filter(s -> !s.isBlank())` |
| `stream()` | Java 9. 0/1 element stream | `opt.stream()` |
| `or(supplier)` | Java 9. Another Optional if empty | `opt.or(() -> Optional.of("backup"))` |

```java
String name = users.stream()
        .filter(u -> u.getId() == 10)
        .map(User::getName)
        .findFirst()
        .orElse("unknown");
```

---

## 6. Primitive streams (avoid boxing)

| Type | Create | Typical terminal |
|------|--------|------------------|
| `IntStream` | `mapToInt`, `IntStream.range`, `Arrays.stream(int[])` | `sum`, `average`, `summaryStatistics` |
| `LongStream` | `mapToLong`, `LongStream.range` | same |
| `DoubleStream` | `mapToDouble` | same |

| Conversion | Direction |
|------------|-----------|
| `mapToInt` / `mapToLong` / `mapToDouble` | `Stream<T>` → primitive stream |
| `boxed()` / `mapToObj` | primitive stream → `Stream<T>` |
| `asLongStream` / `asDoubleStream` | widen primitives |

```java
double avg = products.stream()
        .mapToDouble(Product::getPrice)
        .average()
        .orElse(0.0);
```

---

## 7. Parallel streams

| How | Code |
|-----|------|
| From collection | `list.parallelStream()` |
| Switch mid-pipeline | `.stream().parallel()` |
| Back to sequential | `.sequential()` |

| Do | Don't |
|----|--------|
| Stateless ops: `filter`, `map`, `reduce` with associative functions | Mutate a shared `ArrayList` inside `forEach` |
| `findAny` when any match is enough | Assume `forEach` order |
| Large CPU-bound datasets | Tiny lists (overhead > gain) |
| `forEachOrdered` / `collect` when order matters | Use `limit`/`findFirst` expecting big speedups (they need order) |

```java
int sum = IntStream.rangeClosed(1, 1_000_000)
        .parallel()
        .sum();
```

---

## 8. Full connected example (almost every category in one pipeline)

```java
import java.util.*;
import java.util.stream.Collectors;

record Emp(String name, String dept, int age, int salary, List<String> skills) {}

public class StreamRevisionDemo {
    public static void main(String[] args) {
        List<Emp> team = List.of(
                new Emp("Krishna", "IT", 28, 90000, List.of("Java", "SQL")),
                new Emp("Amit", "IT", 22, 50000, List.of("Java")),
                new Emp("Anu", "HR", 31, 70000, List.of("Excel")),
                new Emp("Ram", "IT", 28, 90000, List.of("Java", "AWS")),
                new Emp("Neha", "HR", 19, 40000, List.of("Excel", "PPT"))
        );

        // source → filter → map → sorted → limit → collect
        List<String> itNames = team.stream()
                .filter(e -> e.dept().equals("IT"))
                .map(Emp::name)
                .sorted()
                .limit(10)
                .toList();

        // primitive stream
        int itPayroll = team.stream()
                .filter(e -> e.dept().equals("IT"))
                .mapToInt(Emp::salary)
                .sum();

        // flatMap nested lists
        Set<String> allSkills = team.stream()
                .flatMap(e -> e.skills().stream())
                .collect(Collectors.toSet());

        // groupingBy + downstream mapping + averaging
        Map<String, Double> avgSalByDept = team.stream()
                .collect(Collectors.groupingBy(
                        Emp::dept,
                        Collectors.averagingInt(Emp::salary)));

        Map<String, List<String>> namesByDept = team.stream()
                .collect(Collectors.groupingBy(
                        Emp::dept,
                        Collectors.mapping(Emp::name, Collectors.toList())));

        // partitioningBy
        Map<Boolean, Long> adultVsMinor = team.stream()
                .collect(Collectors.partitioningBy(e -> e.age() >= 21, Collectors.counting()));

        // match / find / optional
        boolean anyHr = team.stream().anyMatch(e -> e.dept().equals("HR"));
        String highestPaid = team.stream()
                .max(Comparator.comparingInt(Emp::salary))
                .map(Emp::name)
                .orElse("none");

        // joining
        String csv = team.stream().map(Emp::name).collect(Collectors.joining(", "));

        System.out.println(itNames);
        System.out.println(itPayroll);
        System.out.println(allSkills);
        System.out.println(avgSalByDept);
        System.out.println(namesByDept);
        System.out.println(adultVsMinor);
        System.out.println(anyHr);
        System.out.println(highestPaid);
        System.out.println(csv);
    }
}
```

---

## 9. File / I/O streams that must be closed

These implement `AutoCloseable`. Use **try-with-resources** or you leak file handles.

| Source | Close? | Example |
|--------|--------|---------|
| `Files.lines(path)` | **Yes** | `try (Stream<String> s = Files.lines(path)) { return s.filter(...).toList(); }` |
| `Files.list(dir)` | **Yes** | `try (Stream<Path> p = Files.list(dir)) { ... }` |
| `Files.walk(dir)` | **Yes** | recursive listing |
| `BufferedReader.lines()` | Close the **reader** | `try (var br = Files.newBufferedReader(path)) { br.lines()... }` |
| `collection.stream()` | No | Collection stays; stream is just a view |

```java
import java.nio.file.*;
import java.util.stream.Stream;

try (Stream<String> lines = Files.lines(Path.of("data.txt"))) {
    long errors = lines
            .filter(l -> l.contains("ERROR"))
            .count();
}
```

---

## 10. Quick “which method?” decision table

| I want to… | Use |
|------------|-----|
| Keep some elements | `filter` |
| Change each element | `map` / `mapToInt` |
| Unwrap list-of-lists / Optional | `flatMap` |
| Unique values | `distinct` |
| Sort | `sorted` / `sorted(comparator)` |
| First N / skip N | `limit` / `skip` |
| Stop at first failure of a condition (prefix) | `takeWhile` |
| Get a List | `toList()` or `collect(toList())` |
| Get a Map by id | `collect(toMap(key, value))` |
| Group by field | `collect(groupingBy(...))` |
| Split true/false | `collect(partitioningBy(...))` |
| Concatenate strings | `collect(joining(", "))` |
| Sum / avg of a number field | `mapToInt(fn).sum()` / `.average()` |
| Exists? | `anyMatch` |
| First match | `filter(...).findFirst()` |
| One combined value | `reduce` |
| Debug pipeline | `peek` |
| Nested collect after group | `groupingBy(key, mapping/counting/averaging…)` |
| Two summaries at once | `teeing` (Java 12+) |
| Possibly missing result | `Optional` (`orElse`, `orElseThrow`) |
| Big CPU job | `parallelStream()` + associative `reduce`/`sum` |

---

## 11. Common mistakes (revision traps)

| Mistake | What happens | Fix |
|---------|--------------|-----|
| Call two terminals | `IllegalStateException: stream has already been operated upon` | Create a new stream from the source |
| Forget terminal op | Nothing runs (lazy) | Add `collect` / `count` / `forEach` |
| `Stream.generate` / `iterate` without `limit` | Infinite hang | `.limit(n)` or Java 9 `iterate(seed, pred, f)` |
| `toMap` with duplicate keys | `IllegalStateException` | Pass a merge function |
| `forEach` + `list.add` in parallel | Lost/corrupt data | `collect(toList())` |
| `Files.lines` without try-with-resources | File leak | `try (Stream<String> s = ...)` |
| Using `peek` for real logic | Fragile; JIT may skip | Put logic in `map`/`filter`/`forEach` |
| `count()` after `map` that has side effects | Side effects may be optimized away | Don't rely on side effects in `map` |
| `allMatch` on empty stream | Returns `true` (vacuous truth) | Know this for interviews |

---

## 12. Mini memory order (say it out loud)

1. **Get a stream** — `list.stream()`, `Stream.of`, `Files.lines`, `IntStream.range`
2. **Shape it** — `filter` → `map`/`flatMap` → `distinct`/`sorted` → `skip`/`limit`
3. **Finish it** — `collect` / `toList` / `reduce` / `sum` / `anyMatch` / `findFirst` / `forEach`
4. **If grouped** — `Collectors.groupingBy` + downstream (`counting`, `mapping`, `averagingInt`)
5. **If missing** — wrap with `Optional.orElse` / `orElseThrow`

That is the entire Stream API as one connected flow.
