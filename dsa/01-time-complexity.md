# Time complexity

## The one idea to remember

Time complexity answers: **how does the number of steps grow as the input gets bigger?**

We ignore constant factors (`2n` vs `n`) and hardware. We care about the **shape** of growth: if `n` doubles, does work stay almost the same, double, or explode?

The usual notation is **Big O**: an **upper bound** on growth for large `n` (worst case unless you say otherwise).

## What “n” is

`n` is the size of the input you care about:

- array / list length
- string length
- number of nodes in a tree / graph
- sometimes two sizes: `n` and `m` (two arrays, vertices and edges)

Always **name** `n` in an interview: “n is the length of the array.”

## The ladder (slow → fast is inverted: small O is better)

| Name | Notation | When you see it | If n = 1,000 roughly |
|------|----------|-----------------|----------------------|
| Constant | O(1) | HashMap get (average), array index | 1 step |
| Logarithmic | O(log n) | Binary search, balanced tree height | ~10 steps |
| Linear | O(n) | One pass over the array | 1,000 |
| Linearithmic | O(n log n) | Efficient sort (merge/heap/timsort) | ~10,000 |
| Quadratic | O(n²) | Nested loops over the same n | 1,000,000 |
| Cubic | O(n³) | Triple nested loops | 1,000,000,000 |
| Exponential | O(2ⁿ) | Naive recursion over subsets | Impossible for large n |
| Factorial | O(n!) | All permutations | Tiny n only |

**Rule of thumb for coding interviews (rough):**  
O(n) and O(n log n) are usually fine. O(n²) is OK for n up to a few thousand. O(2ⁿ) only for n around 20.

## How to read a piece of Java

### Sequential statements

```java
int x = a + b;     // O(1)
int y = a * b;     // O(1)
```

Add the costs: O(1) + O(1) = **O(1)**.

### One loop

```java
for (int i = 0; i < n; i++) {
    sum += a[i];   // O(1) body
}
```

Body runs n times → **O(n)**.

### Nested loops (same n)

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // O(1)
    }
}
```

n × n → **O(n²)**.

If the inner loop runs `i` times (`j = 0; j < i; j++`), it is still **O(n²)** (about n²/2, constants drop).

### Loop that cuts the problem in half

```java
int i = n;
while (i > 1) {
    i = i / 2;     // or binary search mid
}
```

**O(log n)**.

### Work that depends on another size

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) { }
}
```

**O(n · m)**. Do not call this O(n²) unless n = m.

### Recursion

Time = (number of calls) × (work per call besides recursive calls).

```java
int fact(int n) {
    if (n <= 1) return 1;
    return n * fact(n - 1);
}
```

n calls, O(1) each → **O(n)** time.

```java
int fib(int n) {                    // naive
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

Two branches, overlapping subproblems not cached → **O(2ⁿ)** time.

Memoization / DP turns that into **O(n)**.

## Amortized time

Some operations are usually cheap but occasionally expensive.

**ArrayList.add:** most appends are O(1). When the array is full, it copies to a bigger array (O(n)). Averaged over many appends, that is **amortized O(1)**.

Say “amortized O(1)” for ArrayList add at the end, HashMap put/get **average**, StringBuilder append.

HashMap worst case can be O(n) (everything in one bucket). Interviews usually want **average O(1)** unless they ask worst case.

## Best / average / worst

| | Meaning |
|---|---------|
| Best | Easiest input (e.g. binary search finds the item first try) |
| Average | Typical / random input |
| Worst | Adversarial input (what Big O usually means in interviews) |

Quicksort: average O(n log n), worst O(n²). Mergesort: always O(n log n).

## Big O vs Θ vs Ω (short)

- **O** — at most this fast to grow (upper bound)
- **Ω** — at least this fast (lower bound)
- **Θ** — tightly both (same order)

People say “this is O(n)” when they mean Θ(n). That is accepted in interviews. Do not say a linear scan is O(n²) just because O(n²) is also an upper bound — be tight.

## Java library complexities you should know

| Operation | Time |
|-----------|------|
| `arr[i]` | O(1) |
| `ArrayList.get` / `set` | O(1) |
| `ArrayList.add` at end | amortized O(1) |
| `ArrayList.add` at index 0 | O(n) (shift) |
| `LinkedList.get(i)` | O(n) |
| `HashMap.get/put` | average O(1) |
| `TreeMap.get/put` | O(log n) |
| `HashSet.contains` | average O(1) |
| `String.charAt` | O(1) |
| `String.concat` / `s + t` | O(length of result) |
| `Arrays.sort` / `List.sort` | O(n log n) |
| `Collections.sort` | O(n log n) |

## Common interview mistakes

1. Counting only loops and ignoring `sort` inside → extra **O(n log n)**.
2. Nested loop that is actually O(n) because the inner pointer only moves forward (two pointers).
3. Recursion: forgetting the **call tree** size.
4. Saying HashMap is “always O(1)” — say **average**.
5. String `+` in a loop → **O(n²)** (see String vs StringBuilder notes).

## How to answer in an interview

1. Define n (and m if needed).
2. Walk the dominant loops / recursion.
3. State time for the **whole** function, not one line.
4. Mention average vs worst if the structure is a hash table.
5. If asked to improve: drop a nested loop with a HashMap, or sort + two pointers, etc.

## Tiny checklist

```
O(1)      →  no loop over n; map/array index
O(log n)  →  halve each time
O(n)      →  one pass
O(n log n)→  sort, or log n passes of n
O(n²)     →  compare all pairs / nested n×n
```
