# Chapter 011 - Repeat Work with Kotlin Loops and Ranges

## Why loops are useful

A loop runs code repeatedly. Loops are useful for showing a list of lessons, checking several scores, or calculating a total. They prevent copying the same statements many times.

## `for` loop over a range

```kotlin
for (number in 1..5) {
    println(number)
}
```

The range `1..5` includes both endpoints, so the output is 1, 2, 3, 4, and 5.

Use `until` when the end value should be excluded:

```kotlin
for (index in 0 until 3) {
    println("Item at index $index")
}
```

This prints indexes 0, 1, and 2. The value 3 is not included, which matches common zero-based collection indexes.

## Count in steps or backwards

```kotlin
for (minute in 0..10 step 2) {
    println(minute)
}
```

Output: `0, 2, 4, 6, 8, 10` on separate lines.

Count backwards with `downTo`:

```kotlin
for (countdown in 3 downTo 1) {
    println(countdown)
}
println("Start")
```

The range is inclusive. It prints 3, 2, 1, then Start.

## Loop through a collection

```kotlin
val topics = listOf("Kotlin", "Compose", "State")
for (topic in topics) {
    println("Study: $topic")
}
```

Use `forEach` when it makes the code clear:

```kotlin
topics.forEach { topic ->
    println("Study: $topic")
}
```

For a collection and its indexes, use `forEachIndexed`:

```kotlin
topics.forEachIndexed { index, topic ->
    println("${index + 1}. $topic")
}
```

## `while` loop

A `while` loop repeats as long as its condition is true:

```kotlin
var remaining = 3
while (remaining > 0) {
    println("$remaining task(s) left")
    remaining--
}
```

Make sure something in the loop can eventually make the condition false. Otherwise, the loop may run forever and make an app unresponsive.

## `do while` loop

A `do while` loop checks its condition after running the body, so it runs at least once:

```kotlin
var attempts = 0
do {
    attempts++
} while (attempts < 1)

println(attempts)
```

It prints `1`.

## `break` and `continue`

- `break` exits the nearest loop.
- `continue` skips the rest of the current iteration and starts the next one.

```kotlin
for (number in 1..6) {
    if (number == 3) continue
    if (number == 5) break
    println(number)
}
```

Output is 1, 2, and 4. The value 3 is skipped and the loop ends at 5.

Use these statements sparingly when a normal condition or collection operation is clearer.

## Avoid changing a collection while iterating

Do not remove items from a collection inside a loop over that same collection unless you use a safe supported pattern. It can skip items or cause errors. A safer filter creates a new collection:

```kotlin
val scores = listOf(35, 72, 90, 48)
val passingScores = scores.filter { score -> score >= 50 }
println(passingScores)
```

Result: `[72, 90]`.

## Questions with solved answers

### 1. Does `1..4` include 4?

Yes. The range is inclusive and contains 1, 2, 3, and 4.

### 2. What does `0 until 4` contain?

It contains 0, 1, 2, and 3. The upper bound is excluded.

### 3. When does a `while` loop stop?

It stops when its condition evaluates to false.

### 4. Does a `do while` loop run if its condition starts false?

Yes. It executes the body once before checking the condition.

### 5. What does `continue` do?

It skips the rest of the current iteration and proceeds to the next iteration.

## Exercises with solutions

### Exercise 1: Print 2 through 6

Write a loop that prints every integer from 2 through 6.

**Solution:**

```kotlin
for (value in 2..6) println(value)
```

### Exercise 2: Count list items

Print each topic in a list with a one-based number.

**Solution:**

```kotlin
val topics = listOf("Types", "Functions", "Collections")
topics.forEachIndexed { index, topic ->
    println("${index + 1}. $topic")
}
```

### Exercise 3: Find the loop bug

Why does this loop never finish?

```kotlin
var count = 1
while (count <= 3) {
    println(count)
}
```

**Solution:** `count` never changes, so `count <= 3` always stays true. Increment it inside the loop:

```kotlin
var count = 1
while (count <= 3) {
    println(count)
    count++
}
```

### Exercise 4: Filter completed scores

Given scores `[30, 65, 80]`, produce only scores at least 50.

**Solution:**

```kotlin
val passed = listOf(30, 65, 80).filter { it >= 50 }
```

The result is `[65, 80]`.

## Coding challenge: Total weekly study time

### Task

Given a list of minutes studied each day, calculate the weekly total and count how many days had at least 30 minutes of study.

### Solution

```kotlin
fun main() {
    val dailyMinutes = listOf(20, 35, 0, 45, 30, 15, 60)
    var total = 0
    var focusedDays = 0

    for (minutes in dailyMinutes) {
        total += minutes
        if (minutes >= 30) focusedDays++
    }

    println("Weekly minutes: $total")
    println("Focused days: $focusedDays")
}
```

Expected output:

```text
Weekly minutes: 205
Focused days: 4
```

The loop visits each day's value once, adds it to the total, and conditionally increments the focused-day count.

## Chapter recap

- Use `for` to visit a range or collection.
- `..` includes its upper bound; `until` excludes it.
- `while` checks before each iteration; `do while` checks after the body.
- Change loop state so a `while` loop can end.
- Use `break` and `continue` only when they improve clarity.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
