# Chapter 009 - Use Kotlin Operators and Expressions

## What is an operator?

An operator performs an action on one or more values. Kotlin operators can calculate numbers, compare values, combine conditions, assign new values, and work with bits.

```kotlin
val total = 12 + 8
val isLargeEnough = total >= 20
```

The first line calculates a sum. The second compares it and produces a Boolean result.

## Arithmetic operators

| Operator | Meaning | Example result |
|---|---|---|
| `+` | Add | `8 + 3` is `11` |
| `-` | Subtract | `8 - 3` is `5` |
| `*` | Multiply | `8 * 3` is `24` |
| `/` | Divide | `8.0 / 2` is `4.0` |
| `%` | Remainder | `8 % 3` is `2` |

The remainder operator is useful for repeating patterns. For example, `index % 2 == 0` checks whether an integer is even.

```kotlin
val minutesStudied = 45
val fullHours = minutesStudied / 60
val remainingMinutes = minutesStudied % 60
println("$fullHours hours and $remainingMinutes minutes")
```

Output: `0 hours and 45 minutes`.

## Assignment and update operators

An assignment stores a value in a mutable variable:

```kotlin
var points = 10
points = points + 5
points += 2
points -= 1
```

The compound forms `+=`, `-=`, `*=`, and `/=` combine an operation with reassignment. They require a variable that can be reassigned.

## Comparison operators

Comparisons return a Boolean:

```kotlin
val age = 19
println(age >= 18)  // true
println(age == 21)  // false
println(age != 0)   // true
```

Common comparisons are `==`, `!=`, `<`, `>`, `<=`, and `>=`. Use `==` to test equality. A single `=` assigns a value and is not an equality test.

## Logical operators

Logical operators combine Boolean expressions:

```kotlin
val hasAccount = true
val acceptedTerms = true
val canContinue = hasAccount && acceptedTerms
```

- `&&` means both conditions must be true.
- `||` means at least one condition must be true.
- `!` reverses a Boolean value.

```kotlin
val isWeekend = false
val isHoliday = true
val dayOff = isWeekend || isHoliday // true
val needsLogin = !hasAccount       // false
```

Kotlin uses short-circuit evaluation. In `a && b`, if `a` is false then `b` is not evaluated. In `a || b`, if `a` is true then `b` is not evaluated. This matters when the second expression has work or side effects.

## Precedence and parentheses

Some operations are evaluated before others. Use parentheses when they make intent clearer:

```kotlin
val result = 3 + 4 * 2
val grouped = (3 + 4) * 2
println(result)  // 11
println(grouped) // 14
```

Multiplication has higher precedence than addition. Parentheses can make a formula easier to read and reduce mistakes.

## String templates

The `+` operator can join strings, but templates are often clearer:

```kotlin
val topic = "Compose"
val minutes = 30
val message = "I studied $topic for $minutes minutes"
```

Use `${...}` when inserting an expression:

```kotlin
val summary = "Next lesson is ${minutes + 5} minutes long"
```

## Bitwise operations preview

Kotlin provides named bit operations such as `and`, `or`, `xor`, `shl`, and `shr` for integer values:

```kotlin
val flags = 0b0101
val mask = 0b0001
val hasFlag = (flags and mask) != 0
```

This checks whether the bit represented by `mask` is set in `flags`. Bit operations are useful for compact flags and low-level work, but ordinary app logic should usually use named Booleans for clarity.

## Questions with solved answers

### 1. What does `%` return?

It returns the remainder after integer division. For example, `14 % 4` is `2`.

### 2. What is the difference between `=` and `==`?

`=` assigns a value. `==` compares two values for equality.

### 3. What does `&&` mean?

It produces true only when both Boolean operands are true.

### 4. Why add parentheses to a calculation?

Parentheses make intended grouping explicit and can override normal operator precedence.

### 5. What does short-circuit evaluation mean?

Kotlin may skip evaluating the second operand when the first operand already determines the result.

## Exercises with solutions

### Exercise 1: Calculate a remainder

What is `23 % 5`?

**Solution:** `3`, because five fits into twenty-three four times with three left over.

### Exercise 2: Evaluate a Boolean expression

Given `isMember = true` and `hasPaid = false`, evaluate `isMember && hasPaid`.

**Solution:** `false`, because both sides must be true for `&&` to produce true.

### Exercise 3: Fix the comparison

Correct this line so it tests whether `score` equals 100:

```kotlin
val perfect = score = 100
```

**Solution:**

```kotlin
val perfect = score == 100
```

### Exercise 4: Group the formula

Write a calculation that adds `base` and `tax`, then multiplies the result by `quantity`.

**Solution:**

```kotlin
val total = (base + tax) * quantity
```

### Exercise 5: Check an even number

Write a Boolean expression that checks whether `number` is even.

**Solution:**

```kotlin
val isEven = number % 2 == 0
```

## Coding challenge: Calculate study time

### Task

Given a total number of study minutes, calculate full hours and leftover minutes. Print a friendly summary. Also determine whether the total is at least one hour.

### Solution

```kotlin
fun main() {
    val totalMinutes = 95
    val hours = totalMinutes / 60
    val minutes = totalMinutes % 60
    val studiedAtLeastOneHour = totalMinutes >= 60

    println("Study time: $hours hour(s), $minutes minute(s)")
    println("At least one hour: $studiedAtLeastOneHour")
}
```

Expected output:

```text
Study time: 1 hour(s), 35 minute(s)
At least one hour: true
```

## Chapter recap

- Arithmetic operators calculate values.
- Comparisons produce Booleans.
- Logical operators combine conditions.
- Parentheses clarify grouping and precedence.
- String templates make messages readable.
- Use bitwise operators only when the problem benefits from bits.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
