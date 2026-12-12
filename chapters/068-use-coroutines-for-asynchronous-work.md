# Chapter 068 - Use Coroutines for Asynchronous Work

Coroutines let Kotlin code wait for slow work without blocking a thread. Android apps use them for database calls, network requests, and other tasks that should not freeze the interface.

## Suspend functions

```kotlin
suspend fun loadProfile(id: Int): Profile {
    return api.getProfile(id)
}
```

A suspend function can pause and resume. It must be called from another suspend function or a coroutine. The `suspend` keyword alone does not move work to a background thread; choose an appropriate dispatcher for blocking work.

## Structured concurrency

Tie child coroutines to a lifecycle-aware scope. A ViewModel commonly uses `viewModelScope`; Compose screens can use lifecycle-aware collection for flows. When the owner is cleared, its child work is cancelled.

```kotlin
class ProfileViewModel(private val repository: ProfileRepository) : ViewModel() {
    fun refresh(id: Int) {
        viewModelScope.launch {
            val profile = repository.loadProfile(id)
            // Publish new screen state.
        }
    }
}
```

Avoid `GlobalScope` for ordinary application work because it has no clear owner and can outlive the feature that started it.

## Dispatchers

- `Dispatchers.Main` is for UI-related work.
- `Dispatchers.IO` is for blocking input/output operations.
- `Dispatchers.Default` is for CPU-intensive work.

Prefer making repositories main-safe:

```kotlin
class FileRepository(private val io: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun read(file: File): String = withContext(io) {
        file.readText()
    }
}
```

Injecting a dispatcher also makes tests easier to control.

## Cancellation

Cancellation is cooperative. Suspending functions such as `delay` respond to cancellation. CPU loops should periodically check `isActive` or call `ensureActive()`.

```kotlin
suspend fun calculate(items: List<Int>): Long = withContext(Dispatchers.Default) {
    var total = 0L
    for (item in items) {
        ensureActive()
        total += item
    }
    total
}
```

Do not catch and swallow `CancellationException`. If catching broad exceptions, rethrow cancellation so the parent scope can stop correctly.

## Parallel work

Use `coroutineScope` when several independent tasks must all finish:

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val profile = async { api.getProfile() }
    val summary = async { api.getSummary() }
    Dashboard(profile.await(), summary.await())
}
```

If one child fails, structured concurrency cancels its siblings. Use `supervisorScope` only when child failures should be independent and handled separately.

## Flow basics

A `Flow<T>` emits multiple values over time. It is cold by default: collection starts the upstream work.

```kotlin
fun observeName(): Flow<String> = dao.observeUser().map { it.name }
```

Collect in a lifecycle-aware way in UI so collection stops when the screen is not active. Use `StateFlow` for a current state value that new collectors can read immediately.

## Questions with answers

1. **Does `suspend` automatically use a background thread?** No. Dispatchers and main-safe APIs determine where work runs.
2. **Why avoid `GlobalScope`?** Work has no feature owner and may continue after it is no longer needed.
3. **Which dispatcher suits blocking file I/O?** `Dispatchers.IO`.
4. **What should happen to `CancellationException`?** Let it propagate rather than converting it to an ordinary failure.
5. **When is `async` useful?** For concurrent work when the caller needs each computed result.

## Solved exercises

1. **A database query freezes the UI. What should be fixed?** Make the data operation suspendable/main-safe and run blocking work on an appropriate dispatcher.
2. **A CPU-heavy image transformation runs on Main. Which dispatcher fits better?** `Dispatchers.Default`.
3. **Two independent dashboard requests can run at once.** Use `coroutineScope` with two `async` tasks, then `await` both results.
4. **A user leaves a screen while loading. How should owned work stop?** Launch it in `viewModelScope` or another lifecycle-owned scope so cancellation follows ownership.

## Solved coding challenge: load two resources safely

```kotlin
suspend fun loadHome(): HomeData = coroutineScope {
    val lessons = async { repository.loadLessons() }
    val progress = async { repository.loadProgress() }
    HomeData(
        lessons = lessons.await(),
        progress = progress.await()
    )
}
```

The requests overlap in time. If one fails, the scope cancels the other. If partial results are acceptable, handle each result independently inside a supervisor scope and model partial failure explicitly.

## Chapter recap

Use lifecycle-owned scopes, correct dispatchers, and structured concurrency. Treat cancellation as normal control flow, make repositories main-safe, and use Flow or StateFlow for observable data.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
