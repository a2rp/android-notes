# Chapter 008 - Work with Kotlin Data Types and Type Inference

## Why types matter

A type describes what kind of value a variable can hold and what operations make sense for it. Kotlin checks types before the app runs, helping catch mistakes such as adding a Boolean value to a number.

```kotlin
val lessonTitle: String = "Layouts"
val lessonMinutes: Int = 18
val isComplete: Boolean = false
```

The declared type is part of the value's contract. A function that expects `Int` should receive an integer, not arbitrary text.

## Common Kotlin types

| Type | Example | Typical use |
|---|---|---|
| `Int` | `42` | Whole numbers within the integer range |
| `Long` | `9_000_000_000L` | Larger whole numbers |
| `Double` | `3.14159` | Decimal calculations needing greater precision |
| `Float` | `2.5f` | Decimal values where a Float API is expected |
| `Boolean` | `true` | Yes or no conditions |
| `Char` | `'A'` | One character |
| `String` | `"Android"` | Text |

Use underscores to make large numeric literals easier to read: `1_000_000`. The underscores do not change the value.

## Type inference

When Kotlin can determine a type from the initial value, it can infer it:

```kotlin
val title = "Getting Started" // String
val count = 4                  // Int
val ratio = 0.75               // Double
```

Write an explicit type when it clarifies intent or when inference cannot determine the desired type:

```kotlin
val retryLimit: Int = 3
var selectedTitle: String? = null
```

Here the nullable type explicitly says that `selectedTitle` may have no value yet.

## Whole numbers and decimal numbers

Kotlin distinguishes integer and decimal types. Integer division discards the fractional part:

```kotlin
val wholeResult = 7 / 2
println(wholeResult)
```

Output:

```text
3
```

Use a decimal operand when you need a decimal result:

```kotlin
val decimalResult = 7.0 / 2
println(decimalResult)
```

Output:

```text
3.5
```

For money, consider storing amounts as an integer number of minor units or using a suitable decimal representation. Binary floating point can produce rounding surprises for exact currency arithmetic.

## Convert types deliberately

Kotlin does not silently convert every number type. Use a conversion function when appropriate:

```kotlin
val small: Int = 12
val larger: Long = small.toLong()
val decimal: Double = small.toDouble()
```

Text conversion can fail if the text is not a valid number:

```kotlin
val input = "27"
val parsed = input.toIntOrNull()
println(parsed)
```

`toIntOrNull()` returns an integer for valid integer text and `null` otherwise. This is safer for user input than assuming conversion always succeeds.

## Boolean values

Boolean values are `true` or `false` and can be combined with comparisons:

```kotlin
val score = 82
val passed = score >= 50
println(passed)
```

Output is `true`. A Boolean describes a condition directly. Avoid storing text like `"yes"` when a real Boolean is the intended meaning.

## Characters and strings

Use single quotes for a `Char` and double quotes for a `String`:

```kotlin
val grade: Char = 'A'
val message: String = "Your grade is $grade"
```

The character contains one symbol. The string can contain multiple characters and supports string templates.

## Nullability is part of a type

`String` and `String?` are different types. The first cannot hold null. The second can.

```kotlin
val email: String? = null
val safeLabel = email ?: "No email added"
```

This makes missing data visible. It avoids many accidental null access errors, but it requires the program to decide how missing values should be handled.

## Questions with solved answers

### 1. What type should store `true` or `false`?

Use `Boolean`.

### 2. What is the type of `2.5` by default?

It is a `Double` literal.

### 3. What does `7 / 2` produce when both operands are integers?

It produces `3`, because integer division discards the fractional part.

### 4. Why use `toIntOrNull()` for typed input?

It safely reports invalid input by returning null instead of assuming the text can be parsed.

### 5. How is `String?` different from `String`?

`String?` permits null. `String` does not.

## Exercises with solutions

### Exercise 1: Select a type

Choose a type for a person's age in whole years, a measured temperature with decimals, and whether a task is finished.

**Solution:** Use `Int` for age, `Double` for a decimal temperature, and `Boolean` for completion.

### Exercise 2: Predict integer division

What does `11 / 4` evaluate to if both operands are `Int`?

**Solution:** `2`.

### Exercise 3: Parse safely

Parse the text `"abc"` as an integer without crashing.

**Solution:**

```kotlin
val result = "abc".toIntOrNull()
println(result ?: "Invalid number")
```

It prints `Invalid number` because `abc` is not integer text.

### Exercise 4: Correct a declaration

Fix this code so the value can represent a decimal:

```kotlin
val rating: Int = 4.5
```

**Solution:**

```kotlin
val rating: Double = 4.5
```

## Coding challenge: Calculate lesson averages safely

### Task

Write a Kotlin function that takes a list of integer quiz scores and returns the average as a `Double`. Return null for an empty list.

### Solution

```kotlin
fun averageScore(scores: List<Int>): Double? {
    if (scores.isEmpty()) return null
    return scores.sum().toDouble() / scores.size
}

fun main() {
    println(averageScore(listOf(80, 90, 100)))
    println(averageScore(emptyList()))
}
```

Expected output:

```text
90.0
null
```

Converting the sum to `Double` before division preserves the fractional part. Returning null for no scores makes the empty case explicit.

## Chapter recap

- Types describe the values a variable can hold.
- Kotlin often infers local types, but explicit types can clarify intent.
- Integer division discards fractions.
- Convert values deliberately and parse user input safely.
- Nullability is represented explicitly with nullable types such as `String?`.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
