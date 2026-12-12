# Chapter 020 - Understand Kotlin Coroutines Basics

## Why asynchronous work matters

Some work takes time: reading a file, waiting for a network response, or querying a database. If long work blocks the main thread, the screen may stop responding. Coroutines provide a structured way to suspend and resume work without blocking a thread while waiting.

A coroutine is not automatically a separate thread. It is a unit of suspendable work managed through a coroutine scope and dispatcher.

## Suspend functions

A `suspend` function can pause without blocking its thread and later continue:

```kotlin
suspend fun loadLessonTitle(): String {
    return "Compose fundamentals"
}
```

A suspend function must be called from another suspend function or from a coroutine builder. It does not by itself make work run in the background.

## Launch a coroutine in a scope

A coroutine scope defines a lifetime for work. In an Android screen model, a lifecycle-aware scope can cancel work when its owner is cleared.

Illustrative ViewModel example:

```kotlin
class LessonViewModel : ViewModel() {
    fun refresh() {
        viewModelScope.launch {
            val title = repository.loadLessonTitle()
            // update observable UI state here
        }
    }
}
```

This uses Android lifecycle and coroutine library types that must be included in the project. The ViewModel scope is canceled when that ViewModel is cleared. Avoid launching long-lived screen work in a global scope, because it can outlive the screen and leak resources.

## Dispatchers describe where work runs

- **Main** is for UI-related work and short operations.
- **IO** is for blocking input/output operations such as file or network access.
- **Default** is for CPU-intensive calculations.

A repository can move blocking work to an appropriate dispatcher:

```kotlin
class LessonRepository {
    suspend fun loadFromDisk(): String = withContext(Dispatchers.IO) {
        readLessonFile()
    }
}
```

Many modern libraries already provide suspend functions that handle their own threading. Do not wrap every suspend function in `Dispatchers.IO` without understanding what it does.

## Sequential work reads naturally

```kotlin
suspend fun loadDashboard(): Dashboard {
    val profile = repository.loadProfile()
    val lessons = repository.loadLessons(profile.id)
    return Dashboard(profile, lessons)
}
```

The second call uses the first result. The code looks sequential, while suspension allows the thread to do other work during waits.

## Handle errors

Use normal Kotlin error handling around suspending calls:

```kotlin
viewModelScope.launch {
    try {
        val lessons = repository.loadLessons()
        uiState.value = UiState.Success(lessons)
    } catch (error: IOException) {
        uiState.value = UiState.Error("Could not load lessons")
    }
}
```

Catch expected failures and show an appropriate UI state. Avoid swallowing every error without recording or communicating a useful outcome.

## Cancellation is part of structured work

When a screen is removed or a parent job is canceled, child coroutine work can be canceled. Cancellation helps avoid unnecessary requests and stale updates. Do not catch cancellation and pretend the operation succeeded. If you catch a broad exception, rethrow cancellation when needed.

## Parallel work

When independent tasks can run concurrently, a structured coroutine builder can start them together:

```kotlin
suspend fun loadHomeData(): HomeData = coroutineScope {
    val profile = async { repository.loadProfile() }
    val lessons = async { repository.loadLessons() }
    HomeData(profile.await(), lessons.await())
}
```

Use concurrency only when work is independent and it improves the task. Keep child work inside a structured scope so failures and cancellation are managed together.

## Questions with solved answers

### 1. Does `suspend` mean a function automatically runs on a background thread?

No. It means the function can suspend. The dispatcher and called APIs determine where work runs.

### 2. Why should long work not run on the UI thread?

Blocking the UI thread can make the app unresponsive and cause visible freezes.

### 3. What does a coroutine scope provide?

It defines the lifetime and parent-child relationship of coroutine work.

### 4. Which dispatcher is generally suited to blocking file input/output?

`Dispatchers.IO`, unless the library already manages its own execution context.

### 5. Why is a global coroutine scope risky for screen work?

It may outlive the screen, continue unnecessary work, and update state after the screen is gone.

## Exercises with solutions

### Exercise 1: Identify the blocking risk

A click handler reads a large file synchronously on the UI thread. What is the risk and what general approach should be used?

**Solution:** The UI may freeze while the read blocks. Use a suspendable repository operation on an appropriate I/O context and expose loading and result state to the UI.

### Exercise 2: Choose a dispatcher

Choose a reasonable dispatcher for a large CPU-heavy sorting calculation.

**Solution:** `Dispatchers.Default` is intended for CPU-intensive work.

### Exercise 3: Scope a screen request

Where should a screen's data-loading coroutine usually be launched from in a ViewModel-based app?

**Solution:** A lifecycle-aware ViewModel scope such as `viewModelScope`, so work is tied to the ViewModel lifetime.

### Exercise 4: Handle a failed request

Name a user-facing state to show when a lesson request fails because the network is unavailable.

**Solution:** Set an error state such as `UiState.Error("Check your connection and try again")`, and provide a retry action if appropriate.

## Coding challenge: Load a lesson safely

### Task

Write an illustrative ViewModel function that sets a loading state, loads lessons from a repository, exposes success data, and handles an I/O failure with a friendly error state.

### Solution

```kotlin
sealed interface LessonUiState {
    data object Loading : LessonUiState
    data class Success(val lessons: List<String>) : LessonUiState
    data class Error(val message: String) : LessonUiState
}

class LessonViewModel(
    private val repository: LessonRepository
) : ViewModel() {
    private val _state = MutableStateFlow<LessonUiState>(LessonUiState.Loading)
    val state: StateFlow<LessonUiState> = _state

    fun loadLessons() {
        viewModelScope.launch {
            _state.value = LessonUiState.Loading
            try {
                val lessons = repository.loadLessons()
                _state.value = LessonUiState.Success(lessons)
            } catch (error: IOException) {
                _state.value = LessonUiState.Error("Lessons could not be loaded")
            }
        }
    }
}
```

This is an Android-oriented example and assumes the appropriate lifecycle, coroutine, and flow dependencies and imports. The repository should expose a suspend function and perform blocking work on a suitable dispatcher. A production implementation should also consider retry, cancellation, and other expected errors.

## Chapter recap

- Coroutines support asynchronous, suspendable work.
- `suspend` does not automatically switch threads.
- Scopes define the lifetime of coroutine jobs.
- Use lifecycle-aware scopes for screen-related work.
- Choose dispatchers based on the type of work.
- Expose loading, success, and error states and handle cancellation correctly.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
