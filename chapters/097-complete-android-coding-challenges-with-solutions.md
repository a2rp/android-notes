# Chapter 097 - Complete Android Coding Challenges with Solutions

These challenges combine concepts from earlier chapters. Each problem includes a complete solution and a short explanation. Compile and test solutions in a project configured with the matching dependencies.

## Challenge 1: filter and sort study tasks

**Task:** Return incomplete tasks first, then sort by title without mutating the input list.

```kotlin
fun organized(tasks: List<Task>): List<Task> =
    tasks.sortedWith(compareBy<Task> { it.isComplete }.thenBy { it.title.lowercase() })
```

Booleans sort `false` before `true`, so incomplete items appear first. `sortedWith` returns a new list.

## Challenge 2: safe average progress

**Task:** Calculate completion percentage and avoid division by zero.

```kotlin
fun completionPercent(tasks: List<Task>): Int {
    if (tasks.isEmpty()) return 0
    val done = tasks.count { it.isComplete }
    return done * 100 / tasks.size
}
```

For 3 complete tasks out of 4, this returns 75. Integer division intentionally gives a whole percent.

## Challenge 3: debounced search

**Task:** Search only after the user pauses typing, and cancel outdated work.

```kotlin
val results: StateFlow<List<Lesson>> = query
    .debounce(300)
    .mapLatest { text -> repository.search(text.trim()) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

`mapLatest` cancels the previous transform when a newer query arrives. The repository and API should support cancellation.

## Challenge 4: combine local state with network refresh

**Task:** Show saved lessons immediately and refresh in the background.

```kotlin
val lessons: Flow<List<Lesson>> = dao.observeAll().map { rows -> rows.map { it.toDomain() } }

suspend fun refresh() {
    val remote = api.getLessons()
    dao.replaceAll(remote.map { it.toEntity() })
}
```

The UI observes local data, so cached content remains visible while a refresh is requested. Catch expected errors at a boundary and show a refresh message without removing the cached list.

## Challenge 5: validate form input

**Task:** Require a nonblank title and a valid positive study duration.

```kotlin
data class TaskInput(val title: String, val minutes: Int)
data class Validation(val titleError: String?, val minutesError: String?) {
    val valid get() = titleError == null && minutesError == null
}

fun validate(input: TaskInput) = Validation(
    titleError = if (input.title.isBlank()) "Enter a title" else null,
    minutesError = if (input.minutes !in 1..600) "Use 1 to 600 minutes" else null
)
```

The ViewModel should publish these messages and submit only valid input.

## Challenge 6: make a unique background sync

**Task:** Queue a sync that requires connectivity and does not duplicate an unfinished request.

```kotlin
fun queueSync(context: Context) {
    val request = OneTimeWorkRequestBuilder<SyncWorker>()
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()
        )
        .build()
    WorkManager.getInstance(context).enqueueUniqueWork(
        "lesson-sync",
        ExistingWorkPolicy.KEEP,
        request
    )
}
```

The worker must be idempotent or otherwise protect against repeated delivery, since background work can retry.

## Challenge 7: write a reducer test

**Task:** Verify that marking a task complete changes only the matching task.

```kotlin
fun markDone(tasks: List<Task>, id: Long) = tasks.map { task ->
    if (task.id == id) task.copy(isComplete = true) else task
}

@Test
fun markDoneOnlyChangesSelectedTask() {
    val input = listOf(Task(1, "Read", false), Task(2, "Practice", false))
    val actual = markDone(input, 2)
    assertFalse(actual[0].isComplete)
    assertTrue(actual[1].isComplete)
}
```

The function is immutable and easy to test without Android dependencies.

## Chapter recap

The challenges combine collections, Flows, repositories, validation, WorkManager, and tests. Focus on immutable transformations, cancellation, explicit state, and safe retries.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
