# Character class methods

## What `Character` is

`char` is a 16-bit primitive (UTF-16 code unit). `Character` is its **wrapper class**, like `Integer` for `int`.

You use `Character` when you need:

- utility methods (`isDigit`, `isLetter`, …)
- boxing into collections (`List<Character>`)
- Unicode-aware checks that go beyond ASCII

Most methods are **static**: `Character.isDigit(c)`.

## Methods you will actually use

Assume `char c` or `int codePoint` (for full Unicode; see note below).

### Classification (boolean)

| Method | True when |
|--------|-----------|
| `isDigit(c)` | `'0'`–`'9'` and other Unicode digits (e.g. Arabic digits) |
| `isLetter(c)` | Letters in any language, not only A–Z |
| `isLetterOrDigit(c)` | Letter or digit |
| `isWhitespace(c)` | Space, tab, newline, and other Unicode space |
| `isSpaceChar(c)` | Unicode space separator (not tab/newline) |
| `isUpperCase(c)` / `isLowerCase(c)` | Case of the character |
| `isAlphabetic(c)` | Letters plus some letter-like Unicode |
| `isISOControl(c)` | Control chars (e.g. `\n` is whitespace **and** control) |

ASCII-only checks (common in coding problems):

```java
boolean asciiDigit = c >= '0' && c <= '9';
boolean asciiLetter = (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z');
```

`Character.isDigit('0')` is true. `Character.isDigit('A')` is false.

### Case conversion

```java
char u = Character.toUpperCase('a'); // 'A'
char l = Character.toLowerCase('A'); // 'a'
char t = Character.toTitleCase('ß'); // language-specific; know it exists
```

These return a `char`. They do **not** mutate anything (char is a primitive).

### Digit value (very useful in interviews)

```java
int d = Character.digit('7', 10);  // 7
int hex = Character.digit('F', 16); // 15
int bad = Character.digit('x', 10); // -1  (not a valid digit in that radix)
```

Inverse: `Character.forDigit(15, 16)` → `'f'`.

You can also convert ASCII digits without `Character`:

```java
int d = c - '0';   // only valid if c is '0'..'9'
```

### Boxing / unboxing

```java
Character boxed = Character.valueOf('A'); // prefer valueOf over new Character
char primitive = boxed.charValue();       // or just unbox: char p = boxed;
```

`Character` objects in a range are cached similarly to `Integer` cache for small values.

## `char` vs code point (do not skip this)

Java `char` is a UTF-16 **code unit**. Emoji and many characters need **two** chars (a surrogate pair).

```java
String s = "A😊";
s.length();                    // 3  (A + high surrogate + low surrogate)
s.codePointCount(0, s.length()); // 2  (A and the emoji)
int cp = s.codePointAt(1);     // full emoji code point
Character.isDigit(cp);         // overload that takes int
```

For ASCII-only problems (`a-z`, `0-9`), `char` is enough. For real text, prefer `codePointAt` / `codePoints()`.

## Common patterns

**Count letters and digits**

```java
int letters = 0, digits = 0;
for (char c : s.toCharArray()) {
    if (Character.isLetter(c)) letters++;
    else if (Character.isDigit(c)) digits++;
}
```

**Skip punctuation**

```java
if (!Character.isLetterOrDigit(c)) continue;
```

**Normalize case for palindrome / anagram**

```java
c = Character.toLowerCase(c);
```

## Pitfalls

- `'1'` is a **character**. `1` is an **int**. Do not mix them in your head.
- `Character.isDigit` is **not** only `'0'`–`'9'`. If the problem is ASCII-only, use range checks or `c - '0'`.
- `isWhitespace` includes `\t`, `\n`, `\r`. `isSpaceChar` does not treat those as space.
- Wrapper `Character` can be `null`; primitive `char` cannot.
