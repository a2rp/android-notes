# Chapter 099 - Use Kotlin Interfaces, Inheritance, and Delegation

Kotlin lets related classes share behavior in a few different ways. An interface describes capabilities, inheritance shares a base class, and delegation forwards behavior to another object. Choosing the simplest option keeps Android code easier to test and change.

## Define and implement an interface

An interface describes what an object can do without requiring a particular implementation.

```kotlin
interface ClickTracker {
    fun trackClick(action: String)
}

class ConsoleClickTracker : ClickTracker {
    override fun trackClick(action: String) {
        println("Clicked: $action")
    }
}
```

A class can implement multiple interfaces. This is useful when a ViewModel or service needs a replaceable capability, such as analytics, a clock, or a repository.

```kotlin
interface Clock {
    fun currentMillis(): Long
}

class SystemClock : Clock {
    override fun currentMillis(): Long = System.currentTimeMillis()
}
```

A test can provide a fake clock that returns a fixed value.

## Interface properties and default behavior

Interfaces can declare properties and provide method bodies, but they do not hold per-instance backing state.

```kotlin
interface Labelled {
    val label: String
    fun displayLabel(): String = "Item: $label"
}

class Lesson(override val label: String) : Labelled
```

`Lesson("Compose")` inherits the default implementation and returns `Item: Compose` from `displayLabel()`.

## Abstract classes

Use an abstract class when related types share state or constructor requirements, and cannot be created directly.

```kotlin
abstract class ScreenController(protected val screenName: String) {
    abstract fun render()

    fun logOpen() {
        println("Opened $screenName")
    }
}

class HomeController : ScreenController("Home") {
    override fun render() {
        println("Show home content")
    }
}
```

A class can inherit from only one class, but it can implement several interfaces. Prefer interfaces for independent capabilities and abstract classes only when shared state or base behavior is meaningful.

## Inheritance and overriding

Kotlin classes and methods are final by default. Mark a class `open` to allow subclassing and a member `open` to allow overriding.

```kotlin
open class Message(val text: String) {
    open fun summary(): String = text
}

class ShortMessage(text: String) : Message(text) {
    override fun summary(): String = text.take(20)
}
```

Use inheritance only for a true substitutable relationship. A `ShortMessage` is still a `Message`. If two classes merely need the same helper, composition or a shared function may be simpler.

## Composition and delegation

Composition means an object contains another object and uses it to do work. Kotlin's `by` syntax can automatically forward an interface implementation.

```kotlin
interface TaskStore {
    fun save(title: String)
    fun count(): Int
}

class MemoryTaskStore : TaskStore {
    private val tasks = mutableListOf<String>()
    override fun save(title: String) { tasks.add(title) }
    override fun count(): Int = tasks.size
}

class LoggingTaskStore(private val delegate: TaskStore) : TaskStore by delegate {
    override fun save(title: String) {
        println("Saving task")
        delegate.save(title)
    }
}
```

The wrapper customizes `save`, while `count` is forwarded to the delegate. Delegation is useful for wrappers, adapters, and test-friendly implementations.

## Android example: depend on a capability

```kotlin
interface LessonRepository {
    suspend fun loadTitles(): List<String>
}

class LessonsViewModel(
    private val repository: LessonRepository
) : ViewModel() {
    fun refresh() = viewModelScope.launch {
        // Load through the interface, independent of Room or network details.
        val titles = repository.loadTitles()
    }
}
```

The production app can provide a database-backed repository. A unit test can provide a fake implementation. The ViewModel depends on the capability, not a specific storage class.

## Questions with answers

1. **What does an interface define?** A contract of properties or operations that implementations provide.
2. **Can a Kotlin class implement multiple interfaces?** Yes.
3. **Can it inherit from multiple classes?** No. A class has one direct superclass, but can implement several interfaces.
4. **Why are classes final by default?** It prevents accidental extension and keeps behavior easier to reason about.
5. **When is delegation useful?** When an object should forward an interface to another object while optionally customizing some operations.
6. **Should a ViewModel construct its own Room database?** No. Inject a repository capability so the ViewModel stays independent and testable.

## Solved exercises

1. **Create a capability for saving a note.**

   ```kotlin
   interface NoteWriter {
       suspend fun save(text: String)
   }
   ```

2. **A class needs to be a `Clickable` and `Loggable`. What should it do?** Implement both interfaces and override their required members.
3. **Two unrelated classes have the same `formatDate` helper. Should one inherit from the other?** No. Put the helper in a suitable utility or injected formatter instead of inventing a false relationship.
4. **A wrapper changes only `save`, while all other `TaskStore` operations should pass through.** Use interface delegation and override `save`, as in `LoggingTaskStore`.
5. **A fake repository must return a fixed list.**

   ```kotlin
   class FakeLessonRepository : LessonRepository {
       override suspend fun loadTitles() = listOf("Kotlin", "Compose")
   }
   ```

## Solved coding challenge: switchable greeting service

Create a service that returns a greeting. Implement a production version and a fake version, then use the interface in a class.

```kotlin
interface GreetingService {
    fun greeting(name: String): String
}

class FriendlyGreetingService : GreetingService {
    override fun greeting(name: String) = "Welcome, ${name.trim()}!"
}

class FixedGreetingService : GreetingService {
    override fun greeting(name: String) = "Hello, learner!"
}

class WelcomePresenter(private val service: GreetingService) {
    fun message(name: String): String = service.greeting(name)
}
```

`WelcomePresenter(FixedGreetingService()).message("Asha")` returns `Hello, learner!`. The presenter does not need to know whether the greeting is fixed, localized, or produced by another implementation.

## Chapter recap

Use interfaces for capabilities, abstract classes for meaningful shared state, inheritance for true substitutable types, and delegation to forward behavior. These patterns make dependencies replaceable and Android code easier to test.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
