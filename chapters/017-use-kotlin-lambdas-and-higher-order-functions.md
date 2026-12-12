# Chapter 017 - Use Kotlin Lambdas and Higher Order Functions

## What is a lambda?

A lambda is a function value that can be stored, passed, or called. Lambdas are useful for small pieces of behavior such as responding to a button tap or transforming a list.

```kotlin
val double: (Int) -> Int = { number -> number * 2 }
println(double(5))
```

The type `(Int) -> Int` means the lambda accepts an `Int` and returns an `Int`. The expression after `->` is its result.

## Higher-order functions

A higher-order function accepts another function or returns a function. Collection operations such as `map`, `filter`, and `forEach` are common examples.

```kotlin
val scores = listOf(40, 75, 90)
val passing = scores.filter { score -> score >= 50 }
val labels = passing.map { score -> "Score: $score" }
labels.forEach { label -> println(label) }
```

The filter keeps matching values. The map transforms each retained score. The forEach performs an action for each label.

## Use `it` for a single parameter

When a lambda has one parameter, Kotlin allows the implicit name `it`:

```kotlin
val lengths = listOf("Compose", "State").map { it.length }
```

For a short expression, `it` is convenient. For complex logic, name the parameter so readers can follow the meaning.

## Trailing lambda syntax

If the last function parameter is another function, a lambda can be written outside the parentheses:

```kotlin
val positive = listOf(-2, 0, 5).filter { value -> value > 0 }
```

This style is common in Kotlin APIs and Compose event handlers:

```kotlin
Button(onClick = { println("Button tapped") }) {
    Text("Tap")
}
```

The click behavior is passed as a lambda. The trailing lambda describes the button content.

## Write a higher-order function

```kotlin
fun applyTwice(value: Int, transform: (Int) -> Int): Int {
    return transform(transform(value))
}

val result = applyTwice(3) { number -> number + 2 }
```

The first transform changes 3 to 5. The second changes 5 to 7. Therefore `result` is 7.

## Useful collection operations

```kotlin
val minutes = listOf(10, 20, 30)
val total = minutes.sum()
val longSessions = minutes.filter { it >= 20 }
val labels = minutes.map { "$it min" }
val hasShortSession = minutes.any { it < 15 }
val allPositive = minutes.all { it > 0 }
```

- `any` is true if at least one element matches.
- `all` is true only if every element matches. For an empty collection, `all` is true by definition.
- `count` counts matching elements.
- `find` returns the first matching item or null.

```kotlin
val firstLongSession = minutes.find { it >= 25 }
```

The result is 30.

## Keep lambdas small

A lambda should be short enough to read at its call site. Move complicated work into a named function:

```kotlin
fun isPassing(score: Int): Boolean = score >= 50
val passingScores = scores.filter(::isPassing)
```

This gives the rule a reusable name. The `::` syntax references an existing function.

## Side effects and readability

A transformation such as `map` should usually produce a new value rather than changing unrelated state. Use `forEach` for actions such as logging or a UI event, and avoid hiding complex state changes inside nested lambdas.

## Questions with solved answers

### 1. What does `(Int) -> String` describe?

A function that accepts an integer and returns a string.

### 2. What does `map` do?

It transforms every element and returns a collection of transformed values.

### 3. What does `filter` do?

It returns a collection containing only values that match a condition.

### 4. What does `it` mean in a lambda?

It is Kotlin's implicit parameter name when a lambda has one parameter and no explicit name is written.

### 5. When should lambda logic be moved to a named function?

When the lambda becomes long, complex, or needs reuse, a named function improves clarity.

## Exercises with solutions

### Exercise 1: Square each value

Transform `[2, 3, 4]` into their squares.

**Solution:**

```kotlin
val squares = listOf(2, 3, 4).map { it * it }
```

Result: `[4, 9, 16]`.

### Exercise 2: Keep short titles

Keep only strings shorter than 6 characters from `listOf("Android", "State", "Room")`.

**Solution:**

```kotlin
val shortTitles = listOf("Android", "State", "Room").filter { it.length < 6 }
```

Result: `[State, Room]`.

### Exercise 3: Count completed items

Count completed values in `listOf(true, false, true)`.

**Solution:**

```kotlin
val completedCount = listOf(true, false, true).count { it }
```

Result: `2`.

### Exercise 4: Apply a function

Use `applyTwice(1)` with a transform that multiplies by 3.

**Solution:**

```kotlin
val result = applyTwice(1) { it * 3 }
```

The first application gives 3 and the second gives 9.

## Coding challenge: Build a score report

### Task

Given a list of quiz scores, create a list of labels for passing scores, calculate their count, and determine whether any score is below 30.

### Solution

```kotlin
fun main() {
    val scores = listOf(25, 55, 72, 90)
    val passingLabels = scores
        .filter { score -> score >= 50 }
        .map { score -> "Passed with $score" }
    val passingCount = scores.count { it >= 50 }
    val needsSupport = scores.any { it < 30 }

    println(passingLabels)
    println("Passing count: $passingCount")
    println("Needs support: $needsSupport")
}
```

Expected output:

```text
[Passed with 55, Passed with 72, Passed with 90]
Passing count: 3
Needs support: true
```

The solution separates selection, transformation, counting, and the any-match test into readable operations.

## Chapter recap

- Lambdas are function values.
- Higher-order functions accept or return behavior.
- `map`, `filter`, `count`, `any`, and `all` express common collection tasks.
- Use `it` only when the lambda remains easy to read.
- Give complex or reused logic a descriptive function name.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
