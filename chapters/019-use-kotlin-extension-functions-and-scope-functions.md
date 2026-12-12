# Chapter 019 - Use Kotlin Extension Functions and Scope Functions

## Add a focused helper to an existing type

An extension function lets you call a helper with receiver-style syntax without changing the original class.

```kotlin
fun String.firstLetterOrDash(): String {
    return firstOrNull()?.toString() ?: "-"
}

println("Android".firstLetterOrDash())
println("".firstLetterOrDash())
```

The outputs are `A` and `-`. `String` before the dot in the declaration is the receiver type. Extension functions do not actually modify the class or provide access to its private members.

## Keep extensions discoverable

An extension should describe a focused operation related to its receiver. Avoid creating many vague helpers that make it difficult to know where behavior comes from. Place related extensions in a clear package and use meaningful names.

Example for a study duration:

```kotlin
fun Int.asMinutesLabel(): String = "$this min"

println(25.asMinutesLabel())
```

This prints `25 min`. Only add the extension if that call style improves clarity compared with a normal formatting function.

## Scope functions overview

Kotlin's standard library has scope functions that execute a block with an object as context. Common ones are `let`, `run`, `with`, `apply`, and `also`.

| Function | Block receiver or argument | Returns | Typical use |
|---|---|---|---|
| `let` | `it` argument | Block result | Transform a value or work with a nullable value |
| `run` | `this` receiver | Block result | Compute a result using an object |
| `with` | `this` receiver | Block result | Call several functions on an object |
| `apply` | `this` receiver | Original object | Configure an object |
| `also` | `it` argument | Original object | Perform an extra action, such as logging |

Use them only when they make the intent clearer. Deeply nested scope functions make code harder to follow.

## `let` with nullable values

```kotlin
val nickname: String? = "Ravi"
val greeting = nickname?.let { name -> "Hello, $name" } ?: "Hello, learner"
```

The block runs only when `nickname` is not null. `let` returns the block result, and Elvis supplies the fallback when the receiver is null.

## `apply` to configure

```kotlin
data class DisplayOptions(var title: String = "", var showProgress: Boolean = false)

val options = DisplayOptions().apply {
    title = "Study plan"
    showProgress = true
}
```

Inside `apply`, `this` refers to the new `DisplayOptions`. `apply` returns that same object.

## `also` for an extra action

```kotlin
val lessonTitles = mutableListOf("Types", "Functions")
    .also { println("Created list with ${it.size} titles") }
```

`also` returns the original list. It can be useful for a small side action. Do not use it to hide important app behavior.

## Use ordinary code when it reads better

This:

```kotlin
val label = if (name != null) name.trim() else "Guest"
```

may be clearer than adding a chain of scope functions. The best form is the one a teammate can understand quickly.

## Questions with solved answers

### 1. Does an extension function change the original class?

No. It adds callable syntax for a helper but does not modify the original class or gain access to its private members.

### 2. What does `apply` return?

It returns the receiver object, which is useful for configuration blocks.

### 3. What does `let` return?

It returns the result of the block.

### 4. Which scope function exposes the context object as `it`?

`let` and `also` use the object as the lambda argument named `it` by default.

### 5. Should every object initialization use `apply`?

No. Use it only when it improves readability.

## Exercises with solutions

### Exercise 1: Write a string extension

Create `String.wordCountLabel()` that returns `1 word` for one word and otherwise returns `<count> words`.

**Solution:**

```kotlin
fun String.wordCountLabel(): String {
    val count = trim().split(Regex("\\s+")).count { it.isNotEmpty() }
    return if (count == 1) "1 word" else "$count words"
}
```

An empty string needs deliberate handling. A more complete version is:

```kotlin
fun String.wordCountLabel(): String {
    val words = trim().split(Regex("\\s+")).filter { it.isNotEmpty() }
    return if (words.size == 1) "1 word" else "${words.size} words"
}
```

### Exercise 2: Transform nullable input

Convert a nullable name into uppercase text, or return `Unknown`.

**Solution:**

```kotlin
val label = name?.let { it.uppercase() } ?: "Unknown"
```

### Exercise 3: Configure an object

Use `apply` to create options with title `Home` and progress visible.

**Solution:**

```kotlin
val options = DisplayOptions().apply {
    title = "Home"
    showProgress = true
}
```

### Exercise 4: Choose the right function

You want to log an object and continue with the same object. Which scope function fits?

**Solution:** `also`, because it runs an extra block and returns the receiver.

## Coding challenge: Normalize a display name

### Task

Write a `String` extension that trims whitespace, substitutes `Guest` for blank text, and returns the result in title case for a single name. Show its use.

### Solution

```kotlin
fun String.toDisplayName(): String {
    val clean = trim()
    if (clean.isEmpty()) return "Guest"
    return clean.lowercase().replaceFirstChar { it.titlecase() }
}

fun main() {
    println("  mINA  ".toDisplayName())
    println("   ".toDisplayName())
}
```

Expected output:

```text
Mina
Guest
```

The extension keeps formatting behavior next to the value type while remaining a normal function under the hood.

## Chapter recap

- Extension functions add convenient call syntax without modifying a class.
- `let` transforms a value and is useful with nullable receivers.
- `apply` configures an object and returns it.
- `also` performs a small extra action and returns the same object.
- Prefer straightforward code over unnecessary scope-function chains.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
