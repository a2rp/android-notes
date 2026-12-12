# Chapter 065 - Handle Network Errors and Offline States

Network calls can fail for reasons outside the app: the device may be offline, a server may be unavailable, a response may be invalid, or a request may time out. A reliable app explains what happened and gives a useful next action.

## Distinguish the failure types

- **No connection or DNS failure:** the request could not reach the server.
- **Timeout:** the request took longer than the allowed period.
- **HTTP failure:** a server replied with an error status such as 404 or 500.
- **Parsing failure:** a response arrived but did not match the expected format.
- **Cancellation:** the caller no longer needs the result, often because the screen disappeared. This is not a user-facing error.

Do not display the same generic message for all cases when the user could take a different action.

## Model UI state

```kotlin
sealed interface LessonsState {
    data object Loading : LessonsState
    data class Content(val lessons: List<Lesson>) : LessonsState
    data class Offline(val cached: List<Lesson>) : LessonsState
    data class Error(val message: String, val canRetry: Boolean) : LessonsState
}
```

The UI can display cached data with an offline banner, show an empty state when there are no records, or show a retry action for a temporary failure.

## Retry carefully

A simple retry button can call the same repository operation again. For automatic retries, use bounded exponential backoff:

```kotlin
suspend fun <T> retryIo(
    maxAttempts: Int = 3,
    block: suspend () -> T
): T {
    var delayMs = 500L
    repeat(maxAttempts - 1) {
        try {
            return block()
        } catch (e: IOException) {
            delay(delayMs)
            delayMs *= 2
        }
    }
    return block()
}
```

This waits approximately 500 ms, then 1000 ms, before the final attempt. A production policy should add jitter, respect cancellation, and retry only safe transient failures. Do not automatically retry non-idempotent writes unless the server supports idempotency keys or another duplicate-prevention strategy.

## Cache for useful offline behavior

A repository can expose local data immediately and refresh it from the network:

```kotlin
class LessonRepository(
    private val dao: LessonDao,
    private val api: LessonApi
) {
    fun observeLessons(): Flow<List<LessonEntity>> = dao.observeAll()

    suspend fun refresh(): Result<Unit> = runCatching {
        val remote = api.getLessons()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}
```

The local database becomes a source the screen can keep observing. Decide whether stale cached content is better than a blank error screen, and communicate when data was last refreshed if freshness matters.

## Show actionable messages

Prefer messages such as “You appear to be offline. Showing saved lessons.” or “Could not refresh. Try again.” Avoid exposing raw stack traces, internal endpoint details, or sensitive server messages to users. Log diagnostic details safely for developers.

## Questions with answers

1. **Is coroutine cancellation the same as a network error?** No. Cancellation means work is no longer needed and should normally propagate.
2. **Should an app retry every failed request forever?** No. Use a limited policy and stop when attempts are exhausted.
3. **Which failure may have no HTTP status?** A connection failure or timeout before receiving a response.
4. **Why can automatic POST retries be dangerous?** The first request may have succeeded even if its response was lost, so retrying could create a duplicate.
5. **How does a local database help offline screens?** It can provide previously saved content while the network is unavailable.

## Solved exercises

1. **The server returns 503. What kind of failure is it?** An HTTP server-side failure; a limited retry may be reasonable.
2. **The user navigates away during a request. What should the app do?** Cancel work when appropriate and avoid presenting cancellation as an error.
3. **A cached lesson list exists but refresh fails. What can the UI show?** The saved lessons with a clear stale/offline indicator and a retry action.
4. **Should a payment request be retried blindly?** No. Use an idempotency strategy and confirm the operation state.

## Solved coding challenge: retry button state

```kotlin
data class LessonUiState(
    val lessons: List<Lesson> = emptyList(),
    val refreshing: Boolean = false,
    val message: String? = null
)

fun refresh() = viewModelScope.launch {
    _state.update { it.copy(refreshing = true, message = null) }
    val result = repository.refresh()
    _state.update { current ->
        current.copy(
            refreshing = false,
            message = if (result.isFailure) "Could not refresh. Try again." else null
        )
    }
}
```

The database Flow can continue supplying cached lessons while refresh runs. A visible retry button calls `refresh()` again. In production, classify errors so permanent failures do not invite useless retries.

## Chapter recap

Classify network failures, preserve cancellation, retry only suitable transient operations, and offer cached data when possible. Keep error messages safe and actionable, and make retry limits clear.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
