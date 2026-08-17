# Exception handling

## What an exception is

An exception is an object that represents **failure of a method to complete normally**. Java stops the current path, looks for a matching `catch`, and if none exists, unwinds the stack until the thread's default handler (often printing a stack trace and dying).

## The type hierarchy (draw this in interviews)

```
Throwable
├── Error          // JVM-level: OutOfMemoryError, StackOverflowError — do not catch
└── Exception
    ├── RuntimeException   // unchecked: NPE, IAE, ISE, ArithmeticException, ...
    └── (other Exception)  // checked: IOException, SQLException, ...
```

- **Error**: something is deeply wrong. Catching it is almost never useful.
- **Checked exception**: compiler forces you to `catch` or declare `throws`. Meant for recoverable conditions the caller should acknowledge (`IOException`).
- **Unchecked (`RuntimeException`)**: programming bugs or conditions you may not want every method to declare (`NullPointerException`).

## try / catch / finally / try-with-resources

```java
try {
    // risky work
} catch (IOException e) {
    // handle or wrap
} catch (Exception e) {
    // more general — must be AFTER specific catches
} finally {
    // always runs if the try was entered (except JVM kill / halt)
}
```

**Order:** catch subclasses before superclasses or the compiler rejects unreachable catch.

**finally** runs on success, on catch, and on `return` from try/catch. If both try and finally `return`, the **finally** value wins (do not return from finally).

### try-with-resources (preferred for I/O)

```java
try (BufferedReader br = Files.newBufferedReader(path)) {
    return br.readLine();
} catch (IOException e) {
    throw new UncheckedIOException(e);
}
```

The resource must implement `AutoCloseable`. `close()` is called automatically. Exceptions from `close` are **suppressed** and attached to the primary exception (`getSuppressed()`).

Do not write `br.close()` in `finally` by hand unless you cannot use try-with-resources.

## throw vs throws

```java
public void read() throws IOException {   // declares that callers must handle
    throw new IOException("disk");        // actually creates and throws
}
```

- `throws` is on the **method signature**.
- `throw` is a **statement**.

You can throw only `Throwable` types.

## Creating your own exceptions

```java
public class InsufficientFundsException extends Exception { // checked
    public InsufficientFundsException(String message) {
        super(message);
    }
}

public class InvalidOrderException extends RuntimeException { // unchecked
    public InvalidOrderException(String message) {
        super(message);
    }
}
```

Include a constructor `(String message, Throwable cause)` so you can **wrap** without losing the stack.

## Wrap, do not swallow

**Bad**

```java
try {
    save(user);
} catch (Exception e) {
    // empty — bug is invisible
}
```

**Better**

```java
} catch (SQLException e) {
    throw new IllegalStateException("failed to save user " + userId, e);
}
```

The `, e` (cause) is the difference between a useful log and a mystery.

**Logging and rethrowing:** pick one layer to log, or you get duplicate noise. Prefer wrap-and-throw at low layers, log at the boundary (controller, worker).

## Checked vs unchecked — when to use which

| Use checked | Use unchecked |
|-------------|---------------|
| Caller can reasonably recover (retry file, ask user) | Bug (null, bad index, illegal state) |
| Library I/O, parse formats | Domain invariants in your app (often) |

Modern style in many codebases: **unchecked** at application boundaries, wrap checked I/O once. Frameworks (Spring) prefer runtime exceptions.

## Common exceptions to recognize

| Exception | Typical cause |
|-----------|----------------|
| `NullPointerException` | `.` on null, unboxing null |
| `IllegalArgumentException` | Bad argument (empty id, negative size) |
| `IllegalStateException` | Right method, wrong time (closed stream) |
| `IndexOutOfBoundsException` | Bad list/array index |
| `ClassCastException` | Wrong cast / raw types |
| `NumberFormatException` | `Integer.parseInt("x")` |
| `ArithmeticException` | `/ 0` for ints |
| `ConcurrentModificationException` | Mutating a list while iterating with for-each |

## Multi-catch and rethrow

```java
} catch (IOException | SQLException e) {
    throw new UncheckedIOException(e instanceof IOException
        ? (IOException) e
        : new IOException(e));
}
```

Simpler: wrap in your own runtime type.

Java 7+ **precise rethrow**: if `catch (Exception e) { throw e; }` and try only throws `IOException`, the method can still declare `throws IOException`.

## Assertions vs exceptions

`assert x > 0;` is for **internal invariants** in debug (`-ea`). Do not use asserts for user input or production validation. Use exceptions or validation APIs.

## Interview flow for "how do you handle exceptions?"

1. Do not catch `Error` or generic `Exception` at every layer.
2. Catch the most specific type you can handle.
3. Always pass **cause** when wrapping.
4. Close resources with try-with-resources.
5. Fail fast on bad arguments (`Objects.requireNonNull`, `IllegalArgumentException`).
6. Unchecked for programming errors; checked when the compiler should force a decision.
