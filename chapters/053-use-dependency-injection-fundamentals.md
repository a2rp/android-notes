# Chapter 053 - Use Dependency Injection Fundamentals

## What is dependency injection?

A dependency is an object a class needs to do its work. Dependency injection means providing that object from outside instead of constructing it inside the class.

Without injection, a ViewModel might create its own database and repository. That makes it harder to replace the database with a fake during tests. With injection, the ViewModel receives a repository through its constructor.

```kotlin
class LessonsViewModel(
    private val repository: LessonsRepository
) : ViewModel() {
    // Use repository to load lessons
}
```

The ViewModel does not need to know how the repository is created.

## Constructor injection

Constructor injection makes required dependencies explicit:

```kotlin
class LessonRepository(
    private val localSource: LessonLocalDataSource,
    private val remoteSource: LessonRemoteDataSource
)
```

If a class can be constructed with all needed dependencies, it is usually straightforward to test and reason about.

## Manual dependency container

A small app can create dependencies in one application-level container:

```kotlin
class AppContainer(context: Context) {
    private val database = AppDatabase.create(context)
    val lessonRepository: LessonsRepository = DefaultLessonsRepository(database.lessonDao())
}
```

A ViewModel factory or supported injection framework can provide these objects. Keep object creation centralized rather than scattered across screens.

## Use a framework when complexity justifies it

Dependency injection frameworks automate object graphs, scopes, and factories. They can help larger projects, but they introduce configuration and build concepts. Learn the dependency graph first, then use a framework when it reduces repeated wiring or improves consistency.

Do not inject every primitive value or simple function unnecessarily. Inject objects that represent real dependencies such as repositories, clocks, storage, and API clients.

## Scope and lifetime

Dependencies can live for different durations:

- application lifetime: database or API client;
- feature or navigation graph lifetime: shared flow state;
- screen lifetime: ViewModel or screen controller;
- call lifetime: temporary formatter or request object.

A dependency should not outlive the data it references. Avoid application-scoped objects retaining an Activity context.

## Testing with fakes

```kotlin
class FakeLessonsRepository : LessonsRepository {
    override suspend fun getLessons() = listOf(Lesson(1, "Start"))
}
```

A test can provide this fake and assert the ViewModel's success state. Another fake can return an empty list or throw an expected error to test other states.

## Questions with solved answers

### 1. What is dependency injection?

Providing a class's dependencies from outside instead of constructing them internally.

### 2. Why is constructor injection useful?

It makes required dependencies visible and allows tests to provide alternate implementations.

### 3. Does every tiny object need an injection framework?

No. Use direct construction for simple values and a framework when it reduces real wiring complexity.

### 4. What can a fake repository help test?

Success, empty, and failure behavior without a real network or database.

### 5. Why should an application-scoped dependency avoid an Activity context?

The Activity can be destroyed while the application object remains, which can retain the old UI and cause a memory leak.

## Exercises with solutions

### Exercise 1: Make a class testable

A ViewModel constructs `RealApiClient()` internally. What should change?

**Solution:** Accept an API or repository interface through the constructor and provide the real implementation from a composition root or dependency injection framework.

### Exercise 2: Choose a fake

You need to test an empty result state. What should the fake repository return?

**Solution:** An empty collection from its load method.

### Exercise 3: Choose dependency scope

Where might a database instance live?

**Solution:** At application scope, typically behind a database provider or dependency container, as long as it does not retain short-lived UI objects.

### Exercise 4: Avoid over-injection

A formatting function has no state and only combines two strings. Does it need a DI framework?

**Solution:** No. A simple function can be called directly unless it represents a replaceable dependency needed by tests or architecture.

## Coding challenge: Inject a clock

### Task

Create a greeting service that receives a `Clock` interface, then test it with a fake clock that returns a fixed hour. Show the greeting for hour 9.

### Solved answer

```kotlin
interface Clock {
    fun currentHour(): Int
}

class GreetingService(private val clock: Clock) {
    fun greeting(): String = when (clock.currentHour()) {
        in 5..11 -> "Good morning"
        in 12..17 -> "Good afternoon"
        else -> "Good evening"
    }
}

class FakeMorningClock : Clock {
    override fun currentHour() = 9
}

fun main() {
    println(GreetingService(FakeMorningClock()).greeting())
}
```

Expected output is `Good morning`. The fake makes the result deterministic without depending on the real time.

## Chapter recap

- Inject dependencies from outside to make object creation explicit.
- Constructor injection makes required collaborators visible.
- Fakes let tests cover outcomes without real infrastructure.
- Choose dependency scopes that match object lifetimes.
- Use a framework when it solves real object-wiring complexity.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
