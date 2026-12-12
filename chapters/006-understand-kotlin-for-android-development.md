# Chapter 006 - Understand Kotlin for Android Development

## What Kotlin does in an Android app

Kotlin is a programming language used to describe app behavior. It can define values, functions, data models, screen state, and user interface functions. Android libraries provide platform features, while Kotlin expresses how your app uses them.

Keep the distinction clear:

- Kotlin is a language.
- Android is a platform.
- Android Studio is a development environment.
- Compose is a UI toolkit that can be used with Kotlin.

## A tiny Kotlin program

```kotlin
fun main() {
    println("Hello, Kotlin")
}
```

This is a console-style example. In an Android project, platform components launch the app, but the language elements work the same way.

`fun` introduces a function. `main` is the function name. The braces contain the function body. `println` writes a line to the output.

## Values and variables

Use `val` when a reference should not be reassigned. Use `var` when it must change.

```kotlin
val appName = "Study Tracker"
var completedTopics = 0

completedTopics = completedTopics + 1
println("$appName: $completedTopics complete")
```

Output:

```text
Study Tracker: 1 complete
```

Prefer `val` unless reassignment is needed. It makes code easier to reason about because the value cannot be replaced later.

## Types and type inference

Kotlin can often infer a value's type from its initial value:

```kotlin
val learner = "Asha"   // String
val lessonCount = 5     // Int
val isReady = true      // Boolean
```

You can write the type explicitly when it improves clarity:

```kotlin
val lessonCount: Int = 5
val score: Double = 9.5
```

Types help the compiler detect mistakes. For example, adding an integer to a string without a conversion is not the same as combining two numbers.

## Functions

Functions give a name to a reusable task.

```kotlin
fun makeGreeting(name: String): String {
    return "Hello, $name!"
}

fun main() {
    println(makeGreeting("Asha"))
}
```

`name: String` is a parameter. `: String` after the parentheses declares the return type. The returned string can then be used by another function or by UI code.

For a single expression, Kotlin allows a shorter form:

```kotlin
fun double(value: Int): Int = value * 2
```

## Classes and data classes

A class groups data and behavior. A data class is useful for a model whose main job is to hold values.

```kotlin
data class Lesson(
    val title: String,
    val minutes: Int,
    val isComplete: Boolean = false
)

val firstLesson = Lesson("Kotlin basics", 20)
println(firstLesson.title)
```

The default value means callers may omit `isComplete`. The created object begins with `false`.

## Null safety preview

Kotlin makes nullable values explicit. A `String` cannot hold `null`, while a `String?` can.

```kotlin
val nickname: String? = null
val displayName = nickname ?: "Learner"
println(displayName)
```

The Elvis operator `?:` chooses the value on its right when the left side is null. This is a preview; later work should cover null safety in more detail.

## Collections and simple transformations

```kotlin
val lessons = listOf("Variables", "Functions", "Classes")
val numbered = lessons.mapIndexed { index, title ->
    "${index + 1}. $title"
}

numbered.forEach { println(it) }
```

`listOf` creates a read-only list reference. `mapIndexed` creates a transformed list with each item and its index. `forEach` performs an action for each item.

## Kotlin in a Compose screen

```kotlin
@Composable
fun LessonTitle(title: String) {
    Text(text = "Lesson: $title")
}
```

This is a Kotlin function annotated for Compose. It receives a `String` and describes a text element. It assumes a Compose project with required libraries and imports.

## Read errors as language feedback

When Kotlin reports a type or syntax error, check the smallest relevant expression first.

Example mistake:

```kotlin
val minutes: Int = "twenty"
```

The declared type is `Int`, but the assigned value is a `String`. Fix the value or change the intended type:

```kotlin
val minutes: Int = 20
```

Or, if the data is text:

```kotlin
val minutesLabel: String = "20 minutes"
```

## Questions with solved answers

### 1. What is the difference between Kotlin and Compose?

Kotlin is the language. Compose is a UI toolkit that uses Kotlin functions to describe Android interfaces.

### 2. When should you choose `val`?

Choose `val` when the reference should not be reassigned. It is the preferred default for stable values.

### 3. What does a function parameter do?

It lets a caller provide input to a function, such as a learner name passed to `makeGreeting`.

### 4. What does a return type describe?

It describes the type of value a function gives back to its caller.

### 5. Why write `String?` instead of `String`?

The question mark states that the variable is allowed to contain `null`.

## Exercises with solutions

### Exercise 1: Choose `val` or `var`

The app's name does not change while the app runs. Which declaration is appropriate?

**Solution:**

```kotlin
val appName = "Study Tracker"
```

### Exercise 2: Fix a type mismatch

Correct this declaration so `pageCount` is an integer:

```kotlin
val pageCount: Int = "12"
```

**Solution:**

```kotlin
val pageCount: Int = 12
```

If input arrives as text, convert it safely before using it as a number.

### Exercise 3: Predict the output

```kotlin
fun triple(number: Int): Int = number * 3
println(triple(4))
```

**Solution:** It prints `12` because four multiplied by three equals twelve.

### Exercise 4: Use a default argument

Create a `Lesson` titled `Layout basics` with a duration of 15 minutes and leave it incomplete.

**Solution:**

```kotlin
val lesson = Lesson(title = "Layout basics", minutes = 15)
```

The default `isComplete` value is `false`.

## Coding challenge: Summarize a study session

### Task

Create a `StudySession` data class and a function that returns a readable summary containing the topic and duration. Show the output for a 25-minute session on Kotlin functions.

### Solution

```kotlin
data class StudySession(
    val topic: String,
    val minutes: Int
)

fun sessionSummary(session: StudySession): String {
    return "Studied ${session.topic} for ${session.minutes} minutes"
}

fun main() {
    val session = StudySession("Kotlin functions", 25)
    println(sessionSummary(session))
}
```

Expected output:

```text
Studied Kotlin functions for 25 minutes
```

The model keeps related values together, and the function turns that data into display text.

## Chapter recap

- Kotlin describes app behavior and can describe Compose UI.
- Use `val` for stable references and `var` for reassignment.
- Types make the expected kind of data explicit.
- Functions accept parameters and can return values.
- Data classes are useful for simple models.
- Nullable types make the possibility of missing data visible in code.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
