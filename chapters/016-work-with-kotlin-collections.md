# Chapter 016 - Work with Kotlin Collections

## Store groups of values

A collection stores multiple values. Kotlin provides lists, sets, and maps. Choose the type based on how you need to organize and access data.

- A **List** keeps an ordered sequence and can contain duplicates.
- A **Set** keeps unique values and is useful for membership checks.
- A **Map** stores key-value pairs.

## Lists

`listOf` creates a read-only list reference:

```kotlin
val topics = listOf("Variables", "Functions", "Compose")
println(topics[0])
println(topics.size)
```

Indexes start at zero, so `topics[0]` is `Variables`. Check list size before indexing if the list may be empty.

A mutable list supports updates:

```kotlin
val completedTopics = mutableListOf<String>()
completedTopics.add("Variables")
completedTopics.add("Functions")
completedTopics.remove("Variables")
```

Prefer immutable collection references when possible. Mutable collections are useful when a local algorithm needs to build or edit a group. In Compose, do not mutate UI state in a way that bypasses observable state updates.

## Sets

A set holds unique values:

```kotlin
val tags = mutableSetOf("beginner", "android", "beginner")
println(tags)
println(tags.contains("android"))
```

The duplicate value is stored once. Set iteration order should not be relied on unless using a collection that explicitly guarantees an order.

## Maps

A map associates each key with a value:

```kotlin
val minutesByTopic = mapOf(
    "Kotlin" to 30,
    "Compose" to 45
)

println(minutesByTopic["Compose"])
```

A lookup can return null when a key is missing. Provide a fallback with the Elvis operator:

```kotlin
val minutes = minutesByTopic["Unknown"] ?: 0
```

A mutable map can be updated:

```kotlin
val scores = mutableMapOf("Asha" to 8)
scores["Ravi"] = 10
scores["Asha"] = 9
```

## Transform and filter

Collection operations can create new collections from existing ones:

```kotlin
val minutes = listOf(10, 20, 30, 40)
val doubled = minutes.map { it * 2 }
val longerSessions = minutes.filter { it >= 30 }
```

`doubled` is `[20, 40, 60, 80]`. `longerSessions` is `[30, 40]`.

Use `map` when every item should become a transformed item. Use `filter` when some items should be retained. These operations do not change the original list.

## Aggregate values

```kotlin
val scores = listOf(70, 90, 80)
val total = scores.sum()
val average = scores.average()
val topScore = scores.maxOrNull()
```

For an empty list, `average()` can produce `NaN` and `maxOrNull()` returns null. Decide how your app should represent empty data rather than assuming it never happens.

## Avoid unsafe indexing

```kotlin
val firstTopic = topics.firstOrNull()
val lastTopic = topics.lastOrNull()
```

These return nullable values when the list is empty. This is safer than indexing `[0]` when the list may have no items.

## Collections in a UI model

A screen may display a list of tasks:

```kotlin
data class Task(val id: Int, val title: String, val done: Boolean)

val tasks = listOf(
    Task(1, "Learn lists", false),
    Task(2, "Practice filters", true)
)
val openTasks = tasks.filterNot { it.done }
```

A Compose `LazyColumn` can later display `openTasks`. Keep stable item identifiers when rendering mutable lists so UI updates remain predictable.

## Questions with solved answers

### 1. Which collection allows duplicate values and preserves order?

A List.

### 2. Which collection is useful when each value should be unique?

A Set.

### 3. What does a map store?

Key-value pairs, such as a topic name mapped to its study duration.

### 4. What can a map lookup return when a key is missing?

It can return null, so use a fallback or handle the missing case.

### 5. What is the result of `listOf(1, 2, 3).filter { it > 1 }`?

A new list containing `[2, 3]`.

## Exercises with solutions

### Exercise 1: Get a safe first item

Return the first name from `emptyList<String>()` without throwing an index error.

**Solution:**

```kotlin
val firstName = emptyList<String>().firstOrNull()
```

The result is null.

### Exercise 2: Remove duplicates

Create a collection containing only one copy of each tag from `listOf("ui", "data", "ui")`.

**Solution:**

```kotlin
val uniqueTags = listOf("ui", "data", "ui").toSet()
```

### Exercise 3: Transform values

Convert the durations `[5, 10, 15]` from minutes to seconds.

**Solution:**

```kotlin
val seconds = listOf(5, 10, 15).map { it * 60 }
```

The result is `[300, 600, 900]`.

### Exercise 4: Read a map with a fallback

Look up `"Room"` in a map of tool durations, returning zero when it is absent.

**Solution:**

```kotlin
val roomMinutes = durations["Room"] ?: 0
```

## Coding challenge: Summarize completed tasks

### Task

Given a list of tasks, produce a set of unique titles, a list of completed titles, and the number of remaining tasks.

### Solution

```kotlin
data class TaskInfo(val title: String, val done: Boolean)

fun main() {
    val tasks = listOf(
        TaskInfo("Lists", true),
        TaskInfo("Maps", false),
        TaskInfo("Lists", false)
    )

    val uniqueTitles = tasks.map { it.title }.toSet()
    val completedTitles = tasks.filter { it.done }.map { it.title }
    val remainingCount = tasks.count { !it.done }

    println(uniqueTitles)
    println(completedTitles)
    println("Remaining: $remainingCount")
}
```

Expected results include the unique title set `{Lists, Maps}`, the completed title list `[Lists]`, and `Remaining: 2`. Set display order can vary.

## Chapter recap

- Lists are ordered and may contain duplicates.
- Sets store unique values.
- Maps associate keys with values.
- `map` transforms items, `filter` selects items, and aggregate functions summarize them.
- Handle empty collections and missing keys safely.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
