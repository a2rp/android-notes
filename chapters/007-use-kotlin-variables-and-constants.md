# Chapter 007 - Use Kotlin Variables and Constants

## Store values with names

A variable gives a value a readable name. Instead of repeating a raw value, store it once and refer to it by name.

```kotlin
val learnerName = "Asha"
var completedLessons = 0
```

`learnerName` refers to text. `completedLessons` refers to a number that may change as the learner finishes lessons.

## Prefer `val` for stable values

Use `val` when you do not plan to assign a different value to the variable:

```kotlin
val appTitle = "Daily Study"
val minutesPerLesson = 20
```

Trying to reassign `appTitle` later is a compiler error:

```kotlin
// appTitle = "Another title" // Not allowed because appTitle is a val
```

`val` means the reference cannot be reassigned. If it points to a mutable object, the object's contents may still be mutable. For beginner code, keep the distinction in mind and prefer immutable data where possible.

## Use `var` for changing values

Use `var` only when a value must be reassigned:

```kotlin
var score = 0
score = score + 5
score += 2
println(score)
```

Output:

```text
7
```

The first line initializes `score`. The next lines replace its value using arithmetic. A changing UI value such as a tap count is a common reason for mutable state, though Compose UI state needs a Compose state holder rather than a plain local variable.

## Constants with `const val`

Use `const val` for compile-time constant values that are known before the program runs:

```kotlin
const val MAX_RETRY_COUNT = 3
const val APP_SUPPORT_EMAIL = "help@example.test"
```

The `const` modifier is available only for suitable top-level or object properties with primitive or string types. For values that are stable but computed at runtime, use `val` instead.

```kotlin
val currentYear = java.time.Year.now().value
```

This value is stable after it is initialized, but it depends on runtime information, so it is not a compile-time constant.

## Choose meaningful names

Names should explain a value's role:

```kotlin
val itemPrice = 249.0
val taxRate = 0.18
var selectedTabIndex = 0
```

Avoid vague names such as `x`, `thing`, or `data1` unless their meaning is obvious in a tiny mathematical expression. Kotlin property and variable names usually use lower camel case. Constant names commonly use uppercase words separated by underscores.

## Values are not shared just because names match

```kotlin
var firstCount = 2
var secondCount = firstCount
secondCount = 9
println(firstCount)
println(secondCount)
```

Output:

```text
2
9
```

For integers, assigning one value to another copies the numeric value. Changing `secondCount` does not change `firstCount`.

## Questions with solved answers

### 1. Which should you choose for an app title, `val` or `var`?

Use `val` if the title does not need reassignment.

### 2. Can a `val` point to an object whose properties change?

It can, if the object itself is mutable. `val` prevents reassignment of the reference, not necessarily mutation of the referenced object.

### 3. When is `const val` appropriate?

Use it for a compile-time constant suitable for Kotlin's `const` restrictions, such as a fixed retry limit.

### 4. Why prefer a descriptive variable name?

It communicates the value's purpose and reduces the need for comments or guesswork.

## Exercises with solutions

### Exercise 1: Pick the declaration

The number of unread messages changes. Declare an integer variable for it.

**Solution:**

```kotlin
var unreadMessages = 0
```

### Exercise 2: Use an immutable declaration

Declare the fixed title `My Planner`.

**Solution:**

```kotlin
val screenTitle = "My Planner"
```

### Exercise 3: Fix the reassignment error

```kotlin
val tapCount = 0
tapCount = tapCount + 1
```

**Solution:** Since the value changes, declare it with `var`:

```kotlin
var tapCount = 0
tapCount = tapCount + 1
```

### Exercise 4: Identify a compile-time constant

Should a fixed page size limit be a `const val` or a current user's selected page size be a `const val`?

**Solution:** A fixed page size limit can be `const val`. A user's selected page size changes at runtime and should not be a compile-time constant.

## Coding challenge: Track completed lessons

### Task

Create a constant for the total lesson count, a mutable variable for completed lessons, update it by two, and print a progress sentence.

### Solution

```kotlin
const val TOTAL_LESSONS = 8

fun main() {
    var completedLessons = 0
    completedLessons += 2

    println("$completedLessons of $TOTAL_LESSONS lessons complete")
}
```

Expected output:

```text
2 of 8 lessons complete
```

The total is fixed, while the completed count changes, so their declarations express different intent.

## Chapter recap

- A named value makes code easier to read.
- Prefer `val` for references that should not be reassigned.
- Use `var` when reassignment is necessary.
- Use `const val` only for suitable compile-time constants.
- Choose names that communicate purpose.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
