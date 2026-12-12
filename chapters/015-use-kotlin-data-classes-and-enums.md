# Chapter 015 - Use Kotlin Data Classes and Enums

## Represent related data as a model

A data class is a concise way to represent a value made from several properties. In Android apps, models can describe lessons, users, settings, network results, or database records.

```kotlin
data class Lesson(
    val id: Int,
    val title: String,
    val durationMinutes: Int,
    val isComplete: Boolean = false
)

val lesson = Lesson(1, "Compose basics", 25)
```

The default means a new lesson starts incomplete unless the caller supplies another value.

## Data class value behavior

Data classes provide readable output and compare their primary constructor properties:

```kotlin
val first = Lesson(1, "Compose basics", 25)
val second = Lesson(1, "Compose basics", 25)
println(first == second)
println(first)
```

The equality result is `true` because the values match. The printed representation includes property names and values, which is useful while learning and debugging.

Use `copy` to create a changed value:

```kotlin
val finished = lesson.copy(isComplete = true)
```

The original stays unchanged because its properties are `val`. This is often easier to reason about than modifying shared model objects in many places.

## Enums represent a fixed set of choices

An enum class defines named constants for a finite set of values:

```kotlin
enum class LessonStatus {
    NOT_STARTED,
    IN_PROGRESS,
    COMPLETE
}

val status = LessonStatus.IN_PROGRESS
```

This is safer and clearer than storing status as arbitrary text such as `"started"`, `"in-progress"`, or `"doing"`.

Use `when` to handle each enum value:

```kotlin
fun statusLabel(status: LessonStatus): String = when (status) {
    LessonStatus.NOT_STARTED -> "Not started"
    LessonStatus.IN_PROGRESS -> "In progress"
    LessonStatus.COMPLETE -> "Complete"
}
```

Kotlin can check that every enum case is handled in an exhaustive `when` expression.

## Add properties to enum entries

An enum may store a property for each entry:

```kotlin
enum class Priority(val sortOrder: Int) {
    LOW(1),
    NORMAL(2),
    HIGH(3)
}
```

`Priority.HIGH.sortOrder` is 3. Use a small enum property when it gives a clear meaning to each fixed choice.

## Data class or enum?

Use a **data class** when a value has fields that vary from one instance to another, such as a lesson title and duration. Use an **enum** when one value must be selected from a fixed known set, such as `LOW`, `NORMAL`, or `HIGH`.

For example, `Task(title, dueDate, status)` could use a data class for the task and an enum for its status.

## Keep model types focused

A model should describe data clearly. Avoid making a simple data class responsible for loading files, making network calls, rendering a screen, and storing global state. Separate responsibilities make the code easier to test and maintain.

```kotlin
data class UserProfile(
    val displayName: String,
    val email: String?
)
```

This type describes profile data. Another class or function can load or save it.

## Questions with solved answers

### 1. What is a data class useful for?

It is useful for representing values whose main purpose is to hold related data.

### 2. What does `copy` do?

It creates another data class instance with selected properties changed and the remaining properties copied.

### 3. When should you use an enum?

Use an enum for a small, fixed set of named choices.

### 4. Why is an enum safer than arbitrary status text?

The compiler restricts values to the declared entries, reducing spelling variations and invalid values.

## Exercises with solutions

### Exercise 1: Define a profile

Create a data class with a user ID, display name, and optional bio.

**Solution:**

```kotlin
data class Profile(
    val userId: Long,
    val displayName: String,
    val bio: String? = null
)
```

### Exercise 2: Copy a lesson

Given a lesson named `Layout practice`, create a copy with a 30-minute duration.

**Solution:**

```kotlin
val longerLesson = lesson.copy(durationMinutes = 30)
```

### Exercise 3: Model a network state

Define an enum with loading, success, and error states.

**Solution:**

```kotlin
enum class LoadStatus {
    LOADING,
    SUCCESS,
    ERROR
}
```

### Exercise 4: Match a task status

What should `statusLabel(LessonStatus.COMPLETE)` return?

**Solution:** It returns `Complete`.

## Coding challenge: Summarize a course

### Task

Create a `Course` data class containing a title and a list of lessons. Add a function that counts completed lessons and uses an enum to label progress as `NOT_STARTED`, `IN_PROGRESS`, or `COMPLETE`.

### Solution

```kotlin
data class CourseLesson(val title: String, val isComplete: Boolean)

data class Course(val title: String, val lessons: List<CourseLesson>)

enum class CourseProgress {
    NOT_STARTED,
    IN_PROGRESS,
    COMPLETE
}

fun progressOf(course: Course): CourseProgress {
    if (course.lessons.isEmpty()) return CourseProgress.NOT_STARTED
    val completed = course.lessons.count { it.isComplete }
    return when (completed) {
        0 -> CourseProgress.NOT_STARTED
        course.lessons.size -> CourseProgress.COMPLETE
        else -> CourseProgress.IN_PROGRESS
    }
}

fun main() {
    val course = Course(
        "Android Basics",
        listOf(
            CourseLesson("Setup", true),
            CourseLesson("Compose", false)
        )
    )
    println(progressOf(course))
}
```

Expected output:

```text
IN_PROGRESS
```

The empty-course case is handled explicitly. Otherwise, the number of completed lessons determines the enum value.

## Chapter recap

- Data classes model values made from related properties.
- Data class equality compares constructor property values.
- `copy` creates a modified value without changing the original.
- Enums represent a fixed set of allowed choices.
- Use data classes for variable records and enums for finite categories.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
