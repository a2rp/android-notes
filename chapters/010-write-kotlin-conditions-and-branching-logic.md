# Chapter 010 - Write Kotlin Conditions and Branching Logic

## Let a program choose what to do

Conditions let a program take different actions depending on data or user choices. In an Android app, conditions can decide whether to show an error, enable a button, display a loading indicator, or allow a next step.

```kotlin
val score = 76
if (score >= 50) {
    println("Passed")
} else {
    println("Try again")
}
```

The condition `score >= 50` evaluates to a Boolean. If it is true, the first block runs. Otherwise, the `else` block runs.

## `if` and `else if`

Use `else if` for several mutually exclusive cases:

```kotlin
val temperature = 28

if (temperature >= 35) {
    println("Hot")
} else if (temperature >= 20) {
    println("Comfortable")
} else {
    println("Cool")
}
```

Conditions are checked from top to bottom. The first matching block runs. Order matters. If the broad condition `temperature >= 20` came before `temperature >= 35`, the hot case would never be selected.

## Use `when` for clear choices

`when` is useful when one value has several possible cases:

```kotlin
val selectedTab = "Tasks"

val message = when (selectedTab) {
    "Home" -> "Show the dashboard"
    "Tasks" -> "Show the task list"
    "Profile" -> "Show profile details"
    else -> "Unknown tab"
}

println(message)
```

`when` can also test ranges and conditions:

```kotlin
val score = 84
val grade = when {
    score >= 90 -> "A"
    score >= 80 -> "B"
    score >= 70 -> "C"
    else -> "Needs practice"
}
```

## Conditions in UI logic

A UI may display different content for loading, success, empty, and error states. Model the states clearly instead of scattering unrelated Boolean checks.

```kotlin
val isLoading = false
val hasError = false
val itemCount = 0

val screenMessage = when {
    isLoading -> "Loading..."
    hasError -> "Could not load data"
    itemCount == 0 -> "No tasks yet"
    else -> "Tasks are ready"
}
```

In a real app, a single state model can prevent impossible combinations, such as loading and success being true at the same time. This example demonstrates decision order only.

## Combine conditions

```kotlin
val age = 20
val acceptedTerms = true
val canCreateAccount = age >= 18 && acceptedTerms
```

Both conditions must be true for `canCreateAccount` to be true. Use parentheses when combining several logical expressions so the intended grouping is easy to read.

## Use `if` as an expression

Kotlin `if` can return a value:

```kotlin
val count = 4
val label = if (count == 1) "1 task" else "$count tasks"
```

This is convenient for selecting a value. For a complex decision, use a multi-line `if` or `when` to keep it readable.

## Avoid confusing conditions

Prefer named Boolean variables for complex rules:

```kotlin
val isAccountActive = true
val hasVerifiedEmail = true
val mayUseFeature = isAccountActive && hasVerifiedEmail
```

Instead of writing a long expression repeatedly, give its meaning a name. This helps code review and reduces repeated mistakes.

## Questions with solved answers

### 1. What happens when an `if` condition is false and there is no `else`?

The `if` block is skipped and execution continues after it.

### 2. Why does the order of `else if` checks matter?

The first true condition wins. A broad earlier condition can prevent a more specific later condition from running.

### 3. When is `when` useful?

It is useful when a value can match several cases, such as a selected tab or a result category.

### 4. Can `if` produce a value in Kotlin?

Yes. It can select and return one of two values.

## Exercises with solutions

### Exercise 1: Pass or fail

Print `Pass` for a score of at least 40, otherwise print `Retry`. Solve for score 37.

**Solution:**

```kotlin
val score = 37
val result = if (score >= 40) "Pass" else "Retry"
println(result)
```

It prints `Retry`.

### Exercise 2: Choose a greeting

Use `when` to show a message for `"morning"`, `"evening"`, and all other values.

**Solution:**

```kotlin
val timeOfDay = "evening"
val greeting = when (timeOfDay) {
    "morning" -> "Good morning"
    "evening" -> "Good evening"
    else -> "Hello"
}
```

For the given value, `greeting` is `Good evening`.

### Exercise 3: Find the ordering bug

Why is this logic wrong for a score of 95?

```kotlin
if (score >= 50) result = "Passed"
else if (score >= 90) result = "Excellent"
```

**Solution:** The first condition is already true at 95, so the excellent case is unreachable. Check the more specific high score first:

```kotlin
if (score >= 90) result = "Excellent"
else if (score >= 50) result = "Passed"
else result = "Retry"
```

### Exercise 4: Combine requirements

A lesson can be submitted only if it is complete and the learner is signed in. Write the condition.

**Solution:**

```kotlin
val canSubmit = isComplete && isSignedIn
```

## Coding challenge: Label a study score

### Task

Write a function that maps a score from 0 to 100 into `Excellent` for 90 or higher, `Good` for 70 to 89, `Practice` for 50 to 69, and `Retry` below 50. Return `Invalid score` for values outside 0 through 100.

### Solution

```kotlin
fun scoreLabel(score: Int): String {
    if (score !in 0..100) return "Invalid score"

    return when {
        score >= 90 -> "Excellent"
        score >= 70 -> "Good"
        score >= 50 -> "Practice"
        else -> "Retry"
    }
}

fun main() {
    println(scoreLabel(92))
    println(scoreLabel(68))
    println(scoreLabel(120))
}
```

Expected output:

```text
Excellent
Practice
Invalid score
```

The range check prevents invalid scores from being treated as ordinary results. Remaining conditions are ordered from highest threshold to lowest.

## Chapter recap

- `if` selects a block based on a Boolean condition.
- `else if` handles additional mutually exclusive cases.
- `when` is useful for readable multi-case decisions.
- Kotlin `if` can return a value.
- Order conditions carefully and give complicated rules meaningful names.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
