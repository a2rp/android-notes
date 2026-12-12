# Chapter 014 - Understand Kotlin Classes and Objects

## Model real concepts in code

A class describes a kind of object. It groups data and behavior that belong together. An object is a particular instance made from that class.

```kotlin
class Learner {
    var name: String = "Unknown"
    var completedLessons: Int = 0
}

val learner = Learner()
learner.name = "Mina"
learner.completedLessons = 2
```

`Learner` is the class. `learner` is one object created from it. The object's properties store its current data.

## Primary constructors

A primary constructor declares the values needed to create an object:

```kotlin
class Course(val title: String, val lessonCount: Int)

val course = Course("Android Basics", 20)
println(course.title)
```

Mark a constructor property `val` when it should not be reassigned. Use `var` only when the property must change.

```kotlin
class MutableProfile(var displayName: String)
```

Constructor parameters do not automatically become properties unless declared with `val` or `var`.

## Data classes for models

Use a data class when the main purpose of a class is to hold data:

```kotlin
data class Task(
    val id: Int,
    val title: String,
    val isComplete: Boolean = false
)

val task = Task(1, "Read about classes")
println(task)
```

Data classes provide useful value-based behavior such as readable output, equality, and a `copy` function.

```kotlin
val completeTask = task.copy(isComplete = true)
```

The original `task` remains unchanged because its properties are `val`. The copy has the updated completion value.

## Member functions

A class can contain functions called member functions or methods:

```kotlin
class Counter {
    var value = 0
        private set

    fun increment() {
        value += 1
    }
}

val counter = Counter()
counter.increment()
println(counter.value)
```

`private set` allows reading the property from outside while limiting where it can be changed. This helps protect an object's state.

## Objects and singleton declarations

Kotlin's `object` declaration creates a singleton instance:

```kotlin
object AppSettings {
    const val DEFAULT_PAGE_SIZE = 20
}

println(AppSettings.DEFAULT_PAGE_SIZE)
```

Use a singleton only when one shared instance is genuinely appropriate. Avoid putting all app state into a global object because it makes testing and ownership harder.

## Companion objects

A companion object holds members associated with the class rather than a specific instance:

```kotlin
class UserProfile(val name: String) {
    companion object {
        fun guest(): UserProfile = UserProfile("Guest")
    }
}

val visitor = UserProfile.guest()
```

The factory function `guest` creates a default profile without requiring callers to know the constructor details.

## Encapsulation preview

Encapsulation means controlling access to internal data and exposing clear operations. For example, instead of letting any caller set an invalid lesson count, provide a function that checks the input.

```kotlin
class Progress {
    var completed: Int = 0
        private set

    fun markOneComplete(total: Int) {
        if (completed < total) completed++
    }
}
```

Later chapters will explore visibility and architecture in more detail.

## Questions with solved answers

### 1. What is a class?

A class is a definition that describes the data and behavior of a kind of object.

### 2. What is an object?

An object is a particular instance created from a class.

### 3. What does `val` in a constructor do?

It declares a read-only property initialized from the constructor argument.

### 4. Why choose a data class for a simple model?

It provides useful value-oriented behavior such as readable output, equality, and copying.

### 5. What is a Kotlin `object` declaration?

It declares one shared singleton instance.

## Exercises with solutions

### Exercise 1: Create a book model

Create a data class with title and page count.

**Solution:**

```kotlin
data class Book(val title: String, val pages: Int)
```

### Exercise 2: Copy a model

Given `val task = Task(2, "Practice Kotlin")`, make a copy marked complete.

**Solution:**

```kotlin
val finished = task.copy(isComplete = true)
```

### Exercise 3: Identify the instance

In `val course = Course("Android", 10)`, which name is the class and which is the object variable?

**Solution:** `Course` is the class name. `course` refers to the created object.

### Exercise 4: Protect a counter

Why can `private set` help in the `Counter` example?

**Solution:** It prevents callers from assigning any value directly while allowing them to read the current value. The class controls valid updates through `increment`.

## Coding challenge: Build a lesson tracker model

### Task

Create a `LessonProgress` class with a title and a completion flag. Provide a method to mark it complete and a method that returns a readable summary. Keep callers from directly changing the completion property.

### Solution

```kotlin
class LessonProgress(val title: String) {
    var isComplete: Boolean = false
        private set

    fun markComplete() {
        isComplete = true
    }

    fun summary(): String {
        val status = if (isComplete) "Complete" else "In progress"
        return "$title: $status"
    }
}

fun main() {
    val lesson = LessonProgress("Kotlin classes")
    println(lesson.summary())
    lesson.markComplete()
    println(lesson.summary())
}
```

Expected output:

```text
Kotlin classes: In progress
Kotlin classes: Complete
```

The property setter is private, so callers change the state through the class method.

## Chapter recap

- Classes define object structure and behavior.
- Constructor properties make required data explicit.
- Data classes are useful for value models.
- Member functions operate on object state.
- `object` creates one shared instance; use it deliberately.
- Encapsulation protects valid state transitions.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
