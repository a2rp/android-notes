# Chapter 050 - Use ViewModel for Screen State

## What a ViewModel is for

A ViewModel holds screen-related state and coordinates screen logic across common configuration changes. It can survive an Activity recreation, so the recreated UI can reconnect to the same state holder. It does not survive every process death and should not be treated as permanent storage.

A ViewModel should not hold an Activity, View, or other short-lived UI reference. It can call repositories and expose observable state for the UI.

## Represent screen states

```kotlin
sealed interface LessonsUiState {
    data object Loading : LessonsUiState
    data class Success(val lessons: List<Lesson>) : LessonsUiState
    data class Error(val message: String) : LessonsUiState
}
```

An explicit state model makes the UI states clear. It avoids loosely related flags that can produce ambiguous combinations.

## Expose state through StateFlow

```kotlin
class LessonsViewModel(
    private val repository: LessonRepository
) : ViewModel() {
    private val _uiState = MutableStateFlow<LessonsUiState>(LessonsUiState.Loading)
    val uiState: StateFlow<LessonsUiState> = _uiState.asStateFlow()

    fun loadLessons() {
        viewModelScope.launch {
            _uiState.value = LessonsUiState.Loading
            _uiState.value = try {
                LessonsUiState.Success(repository.loadLessons())
            } catch (error: IOException) {
                LessonsUiState.Error("Lessons could not be loaded")
            }
        }
    }
}
```

The mutable flow is private. Consumers observe the read-only `StateFlow`. Work starts in `viewModelScope`, which is cancelled when the ViewModel is cleared. This example assumes a repository with appropriate suspend behavior and required coroutine dependencies.

## Collect state in Compose

```kotlin
@Composable
fun LessonsRoute(viewModel: LessonsViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    when (val current = state) {
        LessonsUiState.Loading -> CircularProgressIndicator()
        is LessonsUiState.Success -> LessonList(current.lessons)
        is LessonsUiState.Error -> ErrorMessage(current.message)
    }
}
```

Lifecycle-aware collection stops observing when the UI is not in an appropriate active state, according to the API behavior. Pass state to a stateless screen where practical.

## Separate route and content

A route can connect the ViewModel to the UI. A content composable can receive state and callbacks without depending on Android lifecycle classes:

```kotlin
@Composable
fun LessonsContent(state: LessonsUiState, onRetry: () -> Unit) {
    // Render state and report retry action
}
```

This makes previews and UI tests simpler.

## Do not put everything in a ViewModel

A ViewModel is not a replacement for a repository, database, or domain layer. It should coordinate screen state and call dependencies. Keep persistent data in a repository or data source. Inject dependencies rather than constructing databases or network clients inside the ViewModel.

## Questions with solved answers

### 1. Does a ViewModel survive process death automatically?

No. It generally survives configuration recreation, but process death requires saved state and/or durable storage.

### 2. Should a ViewModel store an Activity reference?

No. The Activity may be destroyed while the ViewModel remains, which can leak the old screen.

### 3. Why expose `StateFlow` as read-only?

It prevents UI consumers from changing ViewModel state directly. They observe state and send events through functions.

### 4. What is `viewModelScope` for?

It scopes coroutine work to the ViewModel lifecycle and cancels it when that ViewModel is cleared.

### 5. Where should database code live?

In a data layer or repository, called by the ViewModel through an appropriate interface.

## Exercises with solutions

### Exercise 1: Choose state holder

A search query and results are shared by several composables on one screen. What is a suitable owner?

**Solution:** A screen-level state holder such as a ViewModel, with state exposed through an observable type.

### Exercise 2: Hide mutable state

A ViewModel exposes a public `MutableStateFlow`. What is a better pattern?

**Solution:** Keep the mutable flow private and expose a read-only `StateFlow`.

### Exercise 3: Handle a request failure

What state should the UI receive after a repository read fails?

**Solution:** A clear error state with a user-friendly message and a retry action when retry is appropriate.

### Exercise 4: Process death

A ViewModel contains a draft query, but the process may be killed. What should be considered?

**Solution:** Use saved state for the small query if it should be restored, and reload results from the repository. Persist important user-created data durably.

## Coding challenge: Add retry to a ViewModel

### Task

Extend a lessons ViewModel design with a retry function that starts loading again and updates loading, success, or error state.

### Solved answer

```kotlin
class LessonsViewModel(private val repository: LessonRepository) : ViewModel() {
    private val _state = MutableStateFlow<LessonsUiState>(LessonsUiState.Loading)
    val state: StateFlow<LessonsUiState> = _state.asStateFlow()

    fun retry() {
        viewModelScope.launch {
            _state.value = LessonsUiState.Loading
            try {
                _state.value = LessonsUiState.Success(repository.loadLessons())
            } catch (error: IOException) {
                _state.value = LessonsUiState.Error("Check your connection and try again")
            }
        }
    }
}
```

The UI can call `retry` from an error action. The ViewModel owns the transition, while the repository owns data access. A production implementation should also consider cancellation and expected non-I/O failures.

## Chapter recap

- ViewModels hold screen state across common configuration changes.
- Expose immutable observable state and accept user events through functions.
- Collect state in a lifecycle-aware way.
- Keep Activity references and persistent storage out of the ViewModel itself.
- Use saved state for small restorable values and repositories for durable data.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
