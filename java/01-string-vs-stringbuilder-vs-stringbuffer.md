# String vs StringBuilder vs StringBuffer

## The one idea to remember

`String` is **immutable**. Every concatenation that looks like it "changes" a string actually creates a **new** `String` object.

`StringBuilder` and `StringBuffer` are **mutable**. They change characters in the same object, which is why they are the right tool for building text in a loop.

## How String actually works

```java
String a = "hello";
a.concat(" world");   // return value ignored — a is still "hello"
a = a + " world";     // a now points to a NEW object "hello world"
```

- Literal strings like `"hello"` live in the **string pool**. Two literals with the same content can share one object.
- `new String("hello")` always creates a heap object (and may still intern the literal).
- Methods like `concat`, `substring` (in modern Java), `replace`, `toUpperCase` return **new** strings. The original never changes.

### Why `+` in a loop is slow

```java
String s = "";
for (int i = 0; i < n; i++) {
    s = s + i;   // each step copies the growing string
}
```

If `n` is large, this is **O(n²)** time: copy 1 char, then 2, then 3, … then n.

The compiler may rewrite a **single** expression like `"a" + "b" + "c"` into a `StringBuilder`. It does **not** reliably do that across loop iterations in a way that saves you from quadratic cost. Use `StringBuilder` yourself in loops.

## StringBuilder

- Mutable sequence of characters.
- **Not** thread-safe (no synchronization).
- Fastest of the three for single-threaded building.

```java
StringBuilder sb = new StringBuilder();
sb.append("hello");
sb.append(' ');
sb.append(42);
sb.insert(5, ",");
sb.deleteCharAt(5);
sb.reverse();
String result = sb.toString();   // one String at the end
```

Default capacity is 16. When it fills, it grows (typically `oldCapacity * 2 + 2`). Growing copies the array, so if you know the size, use `new StringBuilder(expectedLength)`.

## StringBuffer

Same API as `StringBuilder` (`append`, `insert`, `delete`, `reverse`, …), but **every mutating method is synchronized**.

Use it only when **multiple threads** share one buffer and you need that safety. In almost all application code (including web requests, each on its own thread), `StringBuilder` is the correct default.

Synchronization makes `StringBuffer` slower under contention and a bit slower even on one thread.

## Side-by-side

| | String | StringBuilder | StringBuffer |
|---|--------|---------------|--------------|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutability) | No | Yes (synchronized) |
| Speed | Slow if you concatenate in a loop | Fast | Slower than Builder |
| Stored in | String pool (literals) + heap | Heap | Heap |
| Typical use | Keys, messages, constants, APIs | Building text, loops | Rare shared mutable buffer |

## Interview answers that score well

1. **"Why is String immutable?"** Security (class names, class-loader paths, network URLs), caching hashCode (HashMap keys), thread safety, string pool reuse.
2. **"equals vs =="** `==` compares references. `equals` compares content for `String`. Two pool literals with the same text can be `==`; two `new String(...)` with the same text are not.
3. **"When StringBuilder?"** Any time you append in a loop or build a string in many steps.
4. **"StringBuffer vs StringBuilder?"** Same methods; Buffer is synchronized; prefer Builder unless you have a documented shared mutable buffer.

## Tiny mental model

```
String         :  "hi"  →  change  →  new object "hi!"
StringBuilder  :  [h][i]  →  append '!'  →  [h][i][!]  (same object)
```
