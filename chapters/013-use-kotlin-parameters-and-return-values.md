# Chapter 013 - Use Kotlin Parameters and Return Values

## Inputs and outputs make functions reusable

A function parameter is an input supplied by its caller. A return value is the output the function sends back. Clear inputs and outputs make functions easier to test and reuse.

```kotlin
fun add(first: Int, second: Int): Int {
    return first + second
}

val result = add(4, 7)
println(result)
```

The function receives two integers and returns their sum. It does not decide where the result must be displayed or stored.

## Parameters have names and types

```kotlin
fun formatLesson(title: String, minutes: Int): String {
    return "$title takes $minutes minutes"
}
```

`title` and `minutes` are parameters. Their types tell the compiler what kinds of values callers may provide. The call supplies arguments:

```kotlin
val text = formatLesson("Compose basics", 25)
```

Parameter order matters when using positional arguments. Named arguments make longer calls easier to understand:

```kotlin
val text = formatLesson(title = "Compose basics", minutes = 25)
```

## Default parameters

A default parameter provides a value when the caller omits an argument:

```kotlin
fun greeting(name: String, ending: String = "!"): String {
    return "Hello, $name$ending"
}

println(greeting("Mina"))
println(greeting("Mina", ending = "."))
```

The first call uses `!`; the second uses a period. Place required parameters before optional ones when that makes calls simpler.

## Return values and early return

A function can return a result from multiple branches:

```kotlin
fun safeAverage(total: Int, count: Int): Double? {
    if (count <= 0) return null
    return total.toDouble() / count
}
```

The nullable return type `Double?` indicates that no average exists when the count is zero or negative. Callers must decide how to handle null.

```kotlin
val average = safeAverage(total = 180, count = 3)
val label = average?.let { "Average: $it" } ?: "No scores yet"
```

## No meaningful result

A function that performs an action but returns no useful value can have the `Unit` return type. Kotlin allows the type to be omitted:

```kotlin
fun printReminder(message: String) {
    println("Reminder: $message")
}
```

The function's purpose is the side effect of printing, not returning a computed value.

## Validate inputs at boundaries

A function should define how it treats invalid values. For example, a percentage must be from 0 to 100:

```kotlin
fun percentageLabel(value: Int): String {
    if (value !in 0..100) return "Invalid percentage"
    return "$value%"
}
```

Validation is especially important when values come from text fields, network responses, or stored data.

## Avoid ambiguous parameter lists

For related values, use a data class rather than a function with many primitive parameters:

```kotlin
data class LessonInfo(val title: String, val durationMinutes: Int)

fun lessonSummary(lesson: LessonInfo): String {
    return "${lesson.title}: ${lesson.durationMinutes} minutes"
}
```

A model groups related data and clarifies what the function expects.

## Questions with solved answers

### 1. What is the difference between an argument and a parameter?

A parameter is the named input in a function declaration. An argument is the actual value passed at a function call.

### 2. Why return a value instead of printing inside every function?

A returned value can be reused by the caller, displayed in a UI, saved, or tested without coupling the function to console output.

### 3. What does `Double?` communicate?

The function may return a `Double` or no value represented by null.

### 4. What does a default argument do?

It lets a caller omit an input and use the default value declared by the function.

## Exercises with solutions

### Exercise 1: Convert Celsius to Fahrenheit

Write a function that receives Celsius as a `Double` and returns Fahrenheit using `C * 9 / 5 + 32`.

**Solution:**

```kotlin
fun toFahrenheit(celsius: Double): Double = celsius * 9 / 5 + 32
```

For 0 Celsius, the result is 32.0.

### Exercise 2: Use a named argument

Call `formatLesson` for a lesson named `State` that takes 15 minutes, using named arguments.

**Solution:**

```kotlin
formatLesson(title = "State", minutes = 15)
```

### Exercise 3: Handle a missing average

Call `safeAverage(0, 0)` and produce the label `No data` if the result is null.

**Solution:**

```kotlin
val average = safeAverage(0, 0)
val label = average?.toString() ?: "No data"
```

### Exercise 4: Validate a page number

Write a function that returns true when the page number is positive.

**Solution:**

```kotlin
fun isValidPage(page: Int): Boolean = page > 0
```

## Coding challenge: Calculate a study reward

### Task

Create a function that accepts completed lesson count and points per lesson. Return the total points. Negative inputs should return zero. Show the result for 4 completed lessons at 10 points each.

### Solution

```kotlin
fun rewardPoints(completed: Int, pointsPerLesson: Int): Int {
    if (completed < 0 || pointsPerLesson < 0) return 0
    return completed * pointsPerLesson
}

fun main() {
    val points = rewardPoints(completed = 4, pointsPerLesson = 10)
    println("Points earned: $points")
}
```

Expected output:

```text
Points earned: 40
```

The function validates both inputs before multiplying and returns a value so different callers can reuse it.

## Chapter recap

- Parameters describe inputs and arguments provide their values.
- Return values make results reusable.
- Default arguments support common values without repeated call-site detail.
- Nullable return types represent cases where a result may not exist.
- Validate data at the boundary where it enters a function.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
