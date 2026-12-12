# Chapter 018 - Handle Null Safety in Kotlin

## Missing values are normal

An app often encounters absent data: a profile may not have a photo, a search may return no match, or a user may leave a field blank. Kotlin's type system makes the possibility of a missing value visible.

A non-null `String` cannot contain null. A nullable `String?` can:

```kotlin
val title: String = "Android basics"
val nickname: String? = null
```

The question mark is part of the type and tells the compiler that the value may be absent.

## Safe calls

Use `?.` to call a property or function only when the receiver is not null:

```kotlin
val nickname: String? = "Mina"
val characterCount = nickname?.length
```

`characterCount` is nullable because `nickname` might be null. If it is null, the safe call produces null rather than throwing an exception.

```kotlin
val missingNickname: String? = null
println(missingNickname?.length)
```

It prints `null`.

## Provide a fallback with Elvis

Use `?:` to supply a fallback when the value on the left is null:

```kotlin
val displayName = nickname ?: "Learner"
```

If `nickname` is null, `displayName` becomes `Learner`.

Safe calls can be combined with Elvis:

```kotlin
val length = nickname?.length ?: 0
```

## Check explicitly

A normal null check can branch safely:

```kotlin
val email: String? = null
if (email != null) {
    println(email.length)
} else {
    println("No email added")
}
```

After the check, Kotlin knows `email` is non-null in that branch.

## Avoid the not-null assertion

The `!!` operator forces a nullable value to be treated as non-null. If it is actually null, the app throws an exception:

```kotlin
val value: String? = null
// println(value!!.length) // Throws at runtime
```

Prefer a safe call, a fallback, or explicit validation. Use `!!` only when a strict invariant has already been proven and a failure is deliberately acceptable, which is uncommon in beginner app code.

## Parse user input safely

Text entered by a user may be missing or invalid. Use safe conversion functions:

```kotlin
fun parseLessonCount(input: String): Int? = input.toIntOrNull()

val count = parseLessonCount("abc")
val message = count?.let { "Lessons: $it" } ?: "Enter a whole number"
```

The invalid value produces the helpful fallback rather than crashing the app.

## Nullable values in models

A nullable property means the information is optional:

```kotlin
data class Profile(
    val name: String,
    val biography: String?
)
```

When displaying an optional biography, decide how the UI should behave if it is absent. Hiding the biography section may be better than showing the word `null`.

## Questions with solved answers

### 1. What does the question mark mean in `String?`?

It means the variable may hold a string or null.

### 2. What does a safe call do?

It performs the access only if the receiver is non-null and otherwise returns null.

### 3. What does the Elvis operator do?

It chooses a fallback value when the expression on its left is null.

### 4. Why is `!!` risky?

It can turn a missing value into a runtime crash.

### 5. How can invalid integer text be handled without a crash?

Use `toIntOrNull()` and handle the nullable result.

## Exercises with solutions

### Exercise 1: Use a fallback

Given `val city: String? = null`, set `displayCity` to `Unknown city` when absent.

**Solution:**

```kotlin
val displayCity = city ?: "Unknown city"
```

### Exercise 2: Get a safe length

Calculate a nullable text's length, using zero if the text is absent.

**Solution:**

```kotlin
val length = text?.length ?: 0
```

### Exercise 3: Parse a number

Parse `"42"` and display `0` if parsing fails.

**Solution:**

```kotlin
val value = "42".toIntOrNull() ?: 0
```

The result is 42.

### Exercise 4: Remove a dangerous assertion

Rewrite `username!!.uppercase()` safely, using `Guest` if the username is absent.

**Solution:**

```kotlin
val label = username?.uppercase() ?: "Guest"
```

## Coding challenge: Validate a profile form

### Task

Write a function that accepts a nullable name and nullable email. Return an error if either is missing or blank. Otherwise return a greeting using the trimmed name and lowercase email.

### Solution

```kotlin
fun profileSummary(name: String?, email: String?): String {
    val cleanName = name?.trim().orEmpty()
    val cleanEmail = email?.trim().orEmpty()

    if (cleanName.isBlank()) return "Name is required"
    if (cleanEmail.isBlank()) return "Email is required"

    return "Hello, $cleanName ($cleanEmail)"
}

fun main() {
    println(profileSummary("  Asha ", " ASHA@EXAMPLE.TEST "))
    println(profileSummary(null, "a@example.test"))
}
```

Expected output:

```text
Hello, Asha (ASHA@EXAMPLE.TEST)
Name is required
```

The example trims surrounding whitespace and rejects missing or blank values. A production email form should also validate the expected email format.

## Chapter recap

- Use nullable types when absence is valid.
- Safe calls avoid accessing a null receiver.
- Elvis provides a fallback.
- Validate optional user input before using it.
- Avoid `!!` because a missing value can crash the app.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
