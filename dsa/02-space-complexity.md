# Space complexity

## The one idea to remember

Space complexity is **how much extra memory grows with input size n**.

Count:

1. **Auxiliary space** — extra arrays, hash maps, recursion stack you allocate.
2. Sometimes **total space** — input + auxiliary.

Interviews almost always want **auxiliary** (extra) space unless they say “including the input.”

An in-place algorithm that only uses a few variables is **O(1)** extra space even if the input array is huge.

## What counts as extra space

**Counts**

- New arrays / lists / maps / sets
- Recursion call stack (each pending call uses a frame)
- Copy of the input (`toCharArray`, `substring` in older Java, `new ArrayList<>(list)`)

**Usually does not count as “extra” in the Big O of the algorithm**

- The input itself
- A handful of integers / pointers (`i`, `j`, `temp`) — still O(1)

Output: if the problem **requires** returning an n-sized array, that output is often stated separately (“O(n) for the answer, O(1) extra besides the answer”). Ask if unclear; many people still say O(n) space when you must store the result.

## The same ladder as time, but for memory

| Extra space | Typical cause |
|-------------|---------------|
| O(1) | A few variables; swapping in the array |
| O(log n) | Recursion depth of binary search / balanced tree; some divide-and-conquer |
| O(n) | Copy of array, HashMap of n keys, recursion depth n (linked list, skewed tree) |
| O(n²) | 2D DP table n×n, adjacency matrix |

## Worked examples

### O(1) extra

```java
int max = a[0];
for (int i = 1; i < a.length; i++) {
    if (a[i] > max) max = a[i];
}
return max;
```

Only `max` and `i`. **O(1)** extra space. Time is O(n).

### O(n) extra — hash set

```java
Set<Integer> seen = new HashSet<>();
for (int x : a) {
    if (!seen.add(x)) return true; // duplicate
}
return false;
```

Up to n integers in the set → **O(n)** extra space. Time average O(n).

### O(n) extra — frequency array (often better constants)

```java
int[] freq = new int[26];  // if only lowercase letters
```

This is **O(1)** if the alphabet size is a **fixed** constant (26), or **O(k)** for alphabet size k. Interviewers accept “O(1) extra because 26 is constant.”

`int[] freq = new int[n]` is **O(n)**.

### Recursion stack is space

```java
int sum(int[] a, int i) {
    if (i == a.length) return 0;
    return a[i] + sum(a, i + 1);
}
```

n stacked calls → **O(n)** extra space, even with no extra arrays.

Binary search recursion: depth log n → **O(log n)** stack. Iterative binary search: **O(1)** extra.

DFS on a tree: O(height). Balanced ~ O(log n), skewed O(n).

### Copying hides O(n)

```java
char[] chars = s.toCharArray(); // O(n) extra
String t = s + "!";             // new string, O(n)
List<Integer> copy = new ArrayList<>(list); // O(n)
```

In-place reverse of a char array you already own can be O(1) extra. Reversing a `String` always allocates a new string (immutable).

## Time vs space tradeoff

You often spend memory to save time:

| Approach | Time | Extra space |
|----------|------|-------------|
| Nested loops to find a pair summing to target | O(n²) | O(1) |
| HashMap of values seen | O(n) | O(n) |
| Sort then two pointers | O(n log n) | O(1) or O(n) depending on sort |

Say this tradeoff out loud. There is no universal winner; constraints decide.

## In-place

**In-place** usually means O(1) extra (or O(log n) if they allow recursion). You overwrite the input.

Caveats:

- Java `Arrays.sort` of objects is not a tiny-constant in-place story the way swapping ints is; primitives use a tuned sort.
- “In-place reverse linked list” still uses O(1) extra pointers; the nodes are the input.

## Parallel / streams (practical Java)

`.parallelStream()` does **not** change Big O of the algorithm, but it uses extra threads and buffers. For complexity theory, still describe the sequential algorithm unless asked.

## How to answer in an interview

1. “Extra space is …” (O(1) / O(n) / O(h) for tree height).
2. Name the structure: “the HashMap can hold n keys.”
3. If recursive: “stack depth is …”
4. If you mutate the input: “O(1) extra, modifying the array.”
5. Separate **output size** if the return value is large.

## Tiny checklist

```
Few ints / swapping          → O(1)
HashMap / array copy / set   → O(n)
2D table n by n              → O(n²)
Recursion depth              → O(depth)  (not “free”)
Fixed alphabet [26]          → O(1)
```
