# ASCII conversion

## What ASCII is

ASCII maps **characters to numbers** 0–127. Java `char` is 0–65535 (UTF-16), so ASCII is a **subset**.

You almost never call a method named "toAscii". You **cast** or **subtract**.

```
character  'A'  'B'  ...  'Z'     'a'  'b'  ...  'z'     '0'  '1'  ...  '9'
decimal     65   66        90      97   98       122      48   49        57
```

Useful constants:

| Char | Decimal | Binary (8-bit) |
|------|---------|----------------|
| `'0'` | 48 | 0011 0000 |
| `'9'` | 57 | 0011 1001 |
| `'A'` | 65 | 0100 0001 |
| `'Z'` | 90 | 0101 1010 |
| `'a'` | 97 | 0110 0001 |
| `'z'` | 122 | 0111 1010 |
| `' '` | 32 | space |
| `'\\n'` | 10 | newline |

`'a' - 'A'` is **32**. That gap is why people write `c | 32` to lowercase ASCII letters (bit trick). Prefer `Character.toLowerCase` unless you are doing a tight ASCII-only problem.

## char ↔ int

```java
char c = 'A';
int ascii = c;           // 65  (widening; char to int)
int ascii2 = (int) c;    // same, explicit

char back = (char) 65;   // 'A'
char fromInt = (char) ascii;
```

Printing:

```java
System.out.println(c);        // A
System.out.println((int) c);  // 65
```

## Digit character ↔ number

```java
char c = '7';
int value = c - '0';     // 7   because '7' - '0' = 55 - 48

char again = (char) (value + '0'); // '7'
```

This is the standard interview conversion. It is valid **only** for `'0'`–`'9'`.

```java
// Safer
if (c < '0' || c > '9') throw new IllegalArgumentException();
int value = c - '0';
```

Or: `Character.getNumericValue(c)` / `Character.digit(c, 10)`.

## Letter index (anagrams, frequency arrays)

```java
char c = 'e';
int idx = c - 'a';       // 4  if c is lowercase a-z
int idxA = c - 'A';      // for uppercase
```

Frequency array of size 26:

```java
int[] freq = new int[26];
for (char ch : s.toCharArray()) {
    freq[ch - 'a']++;
}
```

This **assumes** lowercase English letters. Mixed case: `Character.toLowerCase` first, or use size 128/256 for full ASCII.

## Case conversion with ASCII

```java
char lower = (char) (upper + ('a' - 'A')); // 'A' → 'a'
char upper = (char) (lower - ('a' - 'A')); // 'a' → 'A'
```

Or:

```java
if (c >= 'A' && c <= 'Z') c = (char) (c + 32);
if (c >= 'a' && c <= 'z') c = (char) (c - 32);
```

## String of digits → int (manual parse)

```java
int n = 0;
for (int i = 0; i < s.length(); i++) {
    n = n * 10 + (s.charAt(i) - '0');
}
```

This is how you understand `Integer.parseInt`, and how overflow problems (LeetCode "Reverse Integer", "Atoi") work.

## Bytes vs chars

```java
byte[] bytes = "Hi".getBytes(StandardCharsets.US_ASCII);
String s = new String(bytes, StandardCharsets.US_ASCII);
```

Always pass a charset. `getBytes()` without charset uses the platform default and is a bug waiting to happen.

## Mental checklist for coding problems

1. Need the **number** 7 from `'7'`? → `c - '0'`
2. Need array index 0–25 from `'a'`–`'z'`? → `c - 'a'`
3. Need to print/debug the code? → `(int) c`
4. Need Unicode letters? → do **not** assume ASCII; use `Character` methods
