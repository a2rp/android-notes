# Chapter 051 - Apply Repository and Layered Architecture

## Why separate responsibilities?

A growing app can become difficult to change if screens directly read files, call network APIs, validate business rules, and manage navigation. Layering separates responsibilities so each part has a clear reason to change.

A practical starting model is:

```text
UI -> ViewModel or state holder -> Repository -> local or remote data source
```

Not every small practice app needs many layers. Use separation when it improves testability, clarity, or the ability to replace a data source.

## UI layer

The UI displays state and reports user events. A Compose screen should not contain a large SQL query or HTTP request. It should receive state such as loading, results, and error, then render the appropriate view.

## ViewModel or state holder

The state holder coordinates screen behavior. It can respond to events, call a repository, and expose updated UI state. It should not own the low-level database connection or retain an Activity.

## Repository layer

A repository provides a clear interface for app data. It can decide whether data comes from a local database, a remote service, or a cache. A screen can ask for lessons without knowing every storage detail.

```kotlin
interface LessonRepository {
    suspend fun getLessons(): List<Lesson>
    suspend fun saveLesson(lesson: Lesson)
}
```

An implementation may use a local data source, a remote data source, or both. Keep the interface focused on data needs rather than mirroring every lower-level API method without purpose.

## Data sources

A data source performs a specific kind of access, such as a database query, file read, or network request. It should handle its own technical concerns and expose results to the repository.

## Domain rules

Business rules can be represented in focused functions or a domain layer when the app has enough complexity to benefit. For example, deciding whether a user can complete a course is a rule, while displaying a button is UI.

## Testability through interfaces

A ViewModel can accept a repository interface. A test can provide a fake repository with predictable data instead of making a real network call.

```kotlin
class FakeLessonRepository : LessonRepository {
    override suspend fun getLessons() = listOf(Lesson(1, "Intro"))
    override suspend fun saveLesson(lesson: Lesson) = Unit
}
```

This helps test screen behavior for success, empty, and error cases.

## Avoid architecture ceremony

Do not create an interface, use case, mapper, and module for every two-line operation without a clear benefit. Start with clear responsibilities and add abstraction when there is a real need, such as multiple data sources, complex rules, or difficult tests.

## Questions with solved answers

### 1. What does a repository do?

It provides an app-facing interface to data and can coordinate local, remote, and cached sources.

### 2. Should a Compose screen run SQL directly?

Usually no. The UI should render state and report events; data access belongs behind a repository or data layer.

### 3. Why pass a repository interface into a ViewModel?

It separates the ViewModel from concrete storage details and allows a fake implementation in tests.

### 4. Is more layers always better?

No. Layers should solve real complexity or testability needs. Excessive abstraction can make small features harder to follow.

### 5. Where should a business rule live?

In a focused domain function or state holder appropriate to the rule, not hidden in visual formatting code.

## Exercises with solutions

### Exercise 1: Place responsibilities

A screen displays lessons, a ViewModel handles reload, a repository chooses local or remote data, and a database source runs queries. Is this separation reasonable?

**Solution:** Yes. Each part has a clear role and the UI does not depend on database details.

### Exercise 2: Test an error state

How can a test make a ViewModel receive an error without using a real network?

**Solution:** Inject a fake repository that throws or returns a failure and assert the resulting UI state.

### Exercise 3: Avoid unnecessary abstraction

A small app has one local list and one simple operation. Must it add a separate use-case class for every call?

**Solution:** No. Keep the code direct unless an abstraction improves clarity, reuse, or testing.

### Exercise 4: Identify a layer leak

A composable imports a database DAO and queries it directly. What should change?

**Solution:** Move the query behind a repository and state holder; expose the result as UI state.

## Coding challenge: Define a testable lesson flow

### Task

Define a repository interface, a fake implementation, and a ViewModel method that loads lessons into loading, success, or error state.

### Solved answer

```kotlin
interface LessonsRepository {
    suspend fun getLessons(): List<String>
}

class FakeLessonsRepository : LessonsRepository {
    override suspend fun getLessons() = listOf("Kotlin", "Compose")
}

class LessonsStateViewModel(
    private val repository: LessonsRepository
) : ViewModel() {
    private val _state = MutableStateFlow<LessonsUiState>(LessonsUiState.Loading)
    val state: StateFlow<LessonsUiState> = _state.asStateFlow()

    fun load() {
        viewModelScope.launch {
            _state.value = LessonsUiState.Loading
            _state.value = try {
                LessonsUiState.Success(repository.getLessons().mapIndexed { index, title ->
                    Lesson(index.toLong(), title)
                })
            } catch (error: IOException) {
                LessonsUiState.Error("Could not load lessons")
            }
        }
    }
}
```

The example uses model types introduced earlier and assumes the appropriate coroutine and lifecycle dependencies. A test can inject the fake repository and verify the success state without accessing a real database or network.

## Chapter recap

- Separate UI, state coordination, data access, and business rules when it improves clarity.
- Repositories hide data-source details from screens.
- Interfaces and fakes make behavior easier to test.
- Keep architecture proportional to the app's complexity.
- Avoid screen code reaching directly into databases or network clients.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
