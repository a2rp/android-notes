# Chapter 096 - Practice Android Tasks with Solved Exercises

These exercises combine Kotlin, Compose, data flow, and Android project practices. Read the task, attempt it first, then compare with the worked solution.

## Exercise 1: validate a title

**Task:** Trim a task title and reject it when blank.

**Solution:**

```kotlin
fun normalizeTitle(input: String): Result<String> {
    val title = input.trim()
    return if (title.isBlank()) {
        Result.failure(IllegalArgumentException("Title is required"))
    } else {
        Result.success(title)
    }
}
```

## Exercise 2: summarize completion

**Task:** Given a list of tasks, return completed and remaining counts.

**Solution:**

```kotlin
data class TaskCounts(val completed: Int, val remaining: Int)

fun counts(tasks: List<Task>): TaskCounts {
    val completed = tasks.count { it.isComplete }
    return TaskCounts(completed, tasks.size - completed)
}
```

For an empty list the result is `TaskCounts(0, 0)`.

## Exercise 3: show empty or non-empty content

**Task:** Build a composable that shows an empty message or a task list.

**Solution:**

```kotlin
@Composable
fun TaskContent(tasks: List<Task>, onToggle: (Task) -> Unit) {
    if (tasks.isEmpty()) {
        Text("No tasks yet")
    } else {
        LazyColumn {
            items(tasks, key = { it.id }) { task ->
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Checkbox(task.isComplete, onCheckedChange = { onToggle(task) })
                    Text(task.title)
                }
            }
        }
    }
}
```

## Exercise 4: handle a repository result

**Task:** Convert a result into loading, success, or error state.

**Solution:**

```kotlin
fun <T> stateFor(result: Result<T>): UiState<T> = result.fold(
    onSuccess = { UiState.Success(it) },
    onFailure = { UiState.Error("Could not load data") }
)
```

In a real ViewModel, set loading before starting the asynchronous request and update state when it completes.

## Exercise 5: write an intent-safe ID parser

**Task:** Read a positive numeric item ID from a URI path.

**Solution:**

```kotlin
fun parseId(uri: Uri?): Long? {
    val raw = uri?.lastPathSegment ?: return null
    return raw.toLongOrNull()?.takeIf { it > 0 }
}
```

The repository must still verify that the current user may access the selected record.

## Exercise 6: choose the right background API

**Task:** Select an API for each operation.

**Solution:** A screen-bound search uses a ViewModel coroutine. A queued upload that can wait uses WorkManager. An ongoing user-visible navigation session may use an allowed foreground service. A one-time short calculation runs in an appropriate coroutine dispatcher.

## Exercise 7: test a reducer

**Task:** A reducer increments a counter only when an `Add` action arrives.

**Solution:**

```kotlin
data class CounterState(val value: Int)
sealed interface CounterAction { data object Add : CounterAction }
fun reduce(state: CounterState, action: CounterAction) = when (action) {
    CounterAction.Add -> state.copy(value = state.value + 1)
}

@Test
fun addIncrementsCounter() {
    assertEquals(CounterState(4), reduce(CounterState(3), CounterAction.Add))
}
```

## Chapter recap

These solved exercises practice validation, aggregation, state rendering, result mapping, deep-link input, background API choice, and unit testing. Rebuild each answer from the requirement to strengthen problem-solving skills.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
