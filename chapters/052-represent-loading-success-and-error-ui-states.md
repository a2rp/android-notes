# Chapter 052 - Represent Loading, Success, and Error UI States

## Every asynchronous screen has more than one state

A screen that loads data should represent what the user sees while waiting, after success, when there is no content, and when something fails. If the UI only models a list, an empty list may be mistaken for data that has not loaded yet.

Common states include:

- **Loading**: data is being requested.
- **Success**: data is available.
- **Empty**: the request succeeded but there are no items.
- **Error**: the request failed and the app can explain recovery.

## Model states explicitly

A sealed type represents mutually exclusive outcomes:

```kotlin
sealed interface TaskListState {
    data object Loading : TaskListState
    data object Empty : TaskListState
    data class Content(val tasks: List<Task>) : TaskListState
    data class Error(val message: String) : TaskListState
}
```

The app should not create `Content(emptyList())` if the product wants an explicit Empty state. Choose a model that clearly communicates the screen's intent.

## Render every state

```kotlin
@Composable
fun TaskListScreen(state: TaskListState, onRetry: () -> Unit) {
    when (state) {
        TaskListState.Loading -> CircularProgressIndicator()
        TaskListState.Empty -> EmptyTasksMessage()
        is TaskListState.Content -> TaskList(state.tasks)
        is TaskListState.Error -> ErrorPanel(state.message, onRetry)
    }
}
```

An exhaustive `when` helps the compiler highlight missing cases when the state model changes.

## Keep error messages useful

Show a plain-language message and a recovery path when one exists. Avoid displaying raw exception text or internal server details to users. Log appropriate diagnostic data safely, without secrets or private content.

Examples:

- `Check your connection and try again.`
- `We could not load your tasks. Retry.`
- `No tasks match this filter.`

Distinguish a genuine empty result from a failed request.

## Model retry and stale data

For some screens, showing previously loaded data while refreshing can be better than replacing the whole screen with a spinner. Model refresh status separately if the UI needs both existing content and ongoing work.

A retry should repeat the relevant operation and update state. Avoid retries that produce duplicate writes unless the action is idempotent or protected against duplication.

## Questions with solved answers

### 1. Why separate Empty from Loading?

Loading means a request is in progress. Empty means the request completed successfully and found no items.

### 2. Why use a sealed UI state?

It represents defined alternatives and allows exhaustive handling in the UI.

### 3. Should raw exception messages be shown to users?

Usually no. Use a friendly message and keep diagnostic details in safe logging.

### 4. What is useful during an error?

A clear message and a next step such as retry, edit the query, or continue offline.

### 5. Should every refresh hide existing data?

Not necessarily. If stale data remains useful, keep it visible and indicate that a refresh is in progress.

## Exercises with solutions

### Exercise 1: Classify the outcome

The request succeeds and returns an empty list. Which state is appropriate?

**Solution:** Empty, because the request completed successfully with no results.

### Exercise 2: Classify network failure

The request cannot reach the server. Which state should the UI show?

**Solution:** An Error state with a clear message and retry option where appropriate.

### Exercise 3: Avoid a blank screen

A screen shows nothing while waiting for a long request. What should it show?

**Solution:** A loading indicator or skeleton with accessible status information, followed by success, empty, or error content.

### Exercise 4: Handle refresh with existing data

A user refreshes a list that already has cached items. Should the app remove all data immediately?

**Solution:** Not necessarily. It can keep cached items visible and show a refresh indicator, then replace or update the content when the request completes.

## Coding challenge: Implement state transitions

### Task

Write a reducer that changes a lesson list state for a request start, successful response, empty response, or failure.

### Solved answer

```kotlin
sealed interface LessonListState {
    data object Loading : LessonListState
    data object Empty : LessonListState
    data class Content(val lessons: List<Lesson>) : LessonListState
    data class Error(val message: String) : LessonListState
}

sealed interface LessonListEvent {
    data object RequestStarted : LessonListEvent
    data class RequestSucceeded(val lessons: List<Lesson>) : LessonListEvent
    data object RequestFailed : LessonListEvent
}

fun reduce(state: LessonListState, event: LessonListEvent): LessonListState = when (event) {
    LessonListEvent.RequestStarted -> LessonListState.Loading
    is LessonListEvent.RequestSucceeded ->
        if (event.lessons.isEmpty()) LessonListState.Empty
        else LessonListState.Content(event.lessons)
    LessonListEvent.RequestFailed -> LessonListState.Error("Could not load lessons. Try again.")
}
```

The reducer keeps transition logic explicit. A production feature may preserve previous content during refresh, which would require a richer state model.

## Chapter recap

- Model loading, content, empty, and error distinctly.
- Render all states explicitly and provide recovery actions.
- Keep raw technical errors out of user-facing text.
- Consider retaining cached content during refresh.
- Ensure retries are safe for the operation being repeated.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
