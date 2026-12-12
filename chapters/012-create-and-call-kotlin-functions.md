# Chapter 012 - Create and Call Kotlin Functions

## Give a reusable task a name

A function groups instructions under a name. Call the function when that task is needed. Functions make code easier to reuse, test, and understand.

```kotlin
fun showWelcome() {
    println("Welcome to the study app")
}

fun main() {
    showWelcome()
    showWelcome()
}
```

The function body runs each time `showWelcome()` is called. The parentheses are used both when defining and calling a function.

## Parameters provide input

A parameter lets a caller provide a value:

```kotlin
fun greet(name: String) {
    println("Hello, $name!")
}

greet("Noor")
greet("Dev")
```

The function uses the provided name rather than hard-coding one greeting.

A function can receive multiple parameters:

```kotlin
fun printLesson(title: String, minutes: Int) {
    println("$title takes $minutes minutes")
}
```

Call it with named arguments to improve readability:

```kotlin
printLesson(title = "Kotlin functions", minutes = 25)
```

## Return a value

A function returns a result when its caller needs to use it:

```kotlin
fun double(value: Int): Int {
    return value * 2
}

val result = double(6)
println(result)
```

The type after the colon is the return type. The `return` statement sends the result back to the caller.

For a single expression, use an expression body:

```kotlin
fun minutesToSeconds(minutes: Int): Int = minutes * 60
```

## Default and named arguments

Default arguments make some inputs optional:

```kotlin
fun makeGreeting(name: String, punctuation: String = "!"): String {
    return "Hello, $name$punctuation"
}

println(makeGreeting("Asha"))
println(makeGreeting("Asha", "."))
```

The first call uses the default punctuation. The second supplies a replacement.

## Keep one function focused

A function is easier to test when it has one clear responsibility. Prefer `calculateStudyTotal` and `formatStudySummary` over one large function that reads input, calculates values, updates storage, and prints several unrelated messages.

```kotlin
fun totalMinutes(dailyMinutes: List<Int>): Int {
    return dailyMinutes.sum()
}

fun formatMinutes(total: Int): String {
    return "$total minutes studied"
}
```

These can be combined without mixing responsibilities:

```kotlin
val total = totalMinutes(listOf(20, 30, 15))
println(formatMinutes(total))
```

## Functions and Android UI

Compose uses Kotlin functions to describe pieces of UI:

```kotlin
@Composable
fun LessonCard(title: String, duration: Int) {
    Column {
        Text(text = title)
        Text(text = "$duration minutes")
    }
}
```

The `LessonCard` function can be reused for several lessons by passing different values. It assumes Compose imports and project setup are present. Keep side effects such as network calls out of ordinary UI description functions unless managed through an appropriate effect or state holder.

## Avoid changing input unexpectedly

A function's behavior is easier to reason about when it returns a result instead of unexpectedly changing unrelated state.

Less clear:

```kotlin
var total = 0
fun addMinutes(value: Int) {
    total += value
}
```

Clearer:

```kotlin
fun addMinutes(currentTotal: Int, value: Int): Int {
    return currentTotal + value
}
```

The clearer version shows its inputs and output directly. Android UI state still changes in response to events, but state ownership should be explicit.

## Questions with solved answers

### 1. What is a function parameter?

It is a named input declared by a function so a caller can pass it a value.

### 2. What does a return type describe?

It describes the type of value returned to the caller.

### 3. What happens when a function has a default argument?

A caller may omit that argument, and the declared default value is used.

### 4. Why split a large function into focused functions?

Focused functions are easier to read, reuse, test, and change independently.

### 5. Can a composable function accept parameters?

Yes. Parameters let it display different content while reusing the same UI structure.

## Exercises with solutions

### Exercise 1: Write a greeting function

Create a function that accepts a name and returns `Welcome, <name>!`.

**Solution:**

```kotlin
fun welcome(name: String): String = "Welcome, $name!"
```

### Exercise 2: Calculate a rectangle area

Create a function that accepts width and height as integers and returns their product.

**Solution:**

```kotlin
fun rectangleArea(width: Int, height: Int): Int {
    return width * height
}
```

### Exercise 3: Add a default value

Create a function that formats a lesson duration and defaults the unit to `minutes`.

**Solution:**

```kotlin
fun formatDuration(value: Int, unit: String = "minutes"): String {
    return "$value $unit"
}
```

### Exercise 4: Predict the result

What does `minutesToSeconds(3)` return?

**Solution:** It returns `180`, because three minutes contain 180 seconds.

## Coding challenge: Build a progress summary

### Task

Write a function that receives completed and total lesson counts. It should return a percentage as an integer, return zero when total is zero, and format a summary string.

### Solution

```kotlin
fun completionPercent(completed: Int, total: Int): Int {
    if (total <= 0) return 0
    return (completed * 100) / total
}

fun progressSummary(completed: Int, total: Int): String {
    val percent = completionPercent(completed, total)
    return "$completed of $total lessons complete ($percent%)"
}

fun main() {
    println(progressSummary(3, 4))
    println(progressSummary(0, 0))
}
```

Expected output:

```text
3 of 4 lessons complete (75%)
0 of 0 lessons complete (0%)
```

The zero-total case is handled before division, preventing a division-by-zero error.

## Chapter recap

- Functions package reusable behavior behind a name.
- Parameters provide input and return values provide output.
- Named and default arguments can make calls clearer.
- Focused functions are easier to test and change.
- Composable functions can reuse UI structure with different parameters.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
