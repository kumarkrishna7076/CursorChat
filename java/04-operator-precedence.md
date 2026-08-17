# Operator precedence

## The idea

When an expression has several operators, Java does **not** always go left to right. Each operator has a **precedence** (who binds tighter) and an **associativity** (left-to-right vs right-to-left for the same precedence).

**Golden rule:** if you have to look it up, use parentheses. Interviews still expect the table below.

## Precedence table (high → low)

Same row = same precedence. Then associativity applies.

| Precedence | Operators | Associativity | Meaning |
|------------|-----------|---------------|---------|
| 1 (highest) | `++` `--` (postfix), `[]` `.` `()` | left | postfix, array, member, call |
| 2 | `++` `--` (prefix), `+` `-` (unary), `~` `!` `(type)` `new` | right | unary, cast, new |
| 3 | `*` `/` `%` | left | multiply, divide, remainder |
| 4 | `+` `-` (binary), `+` (string concat) | left | add, subtract, concat |
| 5 | `<<` `>>` `>>>` | left | shifts |
| 6 | `<` `>` `<=` `>=` `instanceof` | left | relational |
| 7 | `==` `!=` | left | equality |
| 8 | `&` | left | bitwise AND |
| 9 | `^` | left | bitwise XOR |
| 10 | `\|` | left | bitwise OR |
| 11 | `&&` | left | logical AND (short-circuit) |
| 12 | `\|\|` | left | logical OR (short-circuit) |
| 13 | `? :` | right | ternary |
| 14 | `=` `+=` `-=` `*=` … | right | assignment |
| 15 (lowest) | `,` in for-loop updates | left | not an expression operator in Java the same way as C |

You do not need to memorize every bit-shift row. You **do** need: unary vs binary, `*` before `+`, `&&` before `||`, comparison before `&&`, assignment last, postfix vs prefix.

## Worked examples

### Arithmetic

```java
int x = 2 + 3 * 4;     // 14, not 20
int y = (2 + 3) * 4;   // 20
int z = 10 - 3 - 2;    // (10 - 3) - 2 = 5  (left associative)
```

### Unary vs binary minus

```java
int a = 5;
int b = -a + 2;   // (-a) + 2
```

### Prefix vs postfix

```java
int i = 1;
int p = i++;      // p = 1, then i becomes 2  (postfix: use, then increment)
int q = ++i;      // i becomes 3, then q = 3  (prefix: increment, then use)
```

Never write `i = i++` in real code. Result is confusing; some interviewers use it as a trap.

### Boolean

```java
boolean r = true || false && false;  // true || (false && false) → true
// && binds tighter than ||
```

Short-circuit:

```java
if (obj != null && obj.isReady()) { }  // isReady skipped if obj is null
if (obj == null || obj.isEmpty()) { }  // isEmpty skipped if obj is null
```

### Equality vs assignment (classic bug)

```java
if (x = 0) { }     // does not compile in Java (int cannot be if-condition)
if (flag = true) { } // compiles if flag is boolean — assigns true, always enters. Bug.
if (flag == true) { } // comparison; still prefer if (flag)
```

### Ternary and assignment

```java
int n = flag ? 1 : 2;           // ternary binds tighter than assignment... wait
// Actually assignment is lower, so this is n = (flag ? 1 : 2) which is what you want.

int a, b;
a = b = 3;                      // right associative: a = (b = 3)
```

### Cast vs multiply

```java
double d = (double) 1 / 2;   // 0.5  — cast binds to 1, then divide
double e = (double) (1 / 2); // 0.0  — int division first
```

### String concat vs addition

```java
System.out.println(1 + 2 + "x");   // "3x"
System.out.println("x" + 1 + 2);   // "x12"  left to right: ("x"+1) then +2
System.out.println("x" + (1 + 2)); // "x3"
```

## Bitwise vs logical (interview trap)

- `&` `|` on **booleans** evaluate **both** sides (no short-circuit).
- `&&` `||` short-circuit.
- `&` `|` `^` on **ints** are bitwise.

```java
int flags = 5 & 3;   // 1  (0101 & 0011)
boolean both = a & b; // both a and b evaluated
```

## How to evaluate any expression in an interview

1. Parentheses first.
2. Unary / postfix / cast.
3. `*` `/` `%`
4. `+` `-`
5. Comparisons
6. `&&` then `||`
7. Ternary
8. Assignment
9. When still tied, left-to-right except unary, ternary, assignment (right-to-left).

When in doubt, **add parentheses in the code** and explain the original precedence in words.
