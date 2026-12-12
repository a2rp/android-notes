# Chapter 101 - Model Errors with Sealed Types and Exceptions

Errors can be expected outcomes, such as invalid input or no network, or unexpected programming failures. A clear model helps callers handle expected outcomes without hiding bugs.

## Use sealed types for finite states

A sealed hierarchy lists the valid alternatives in one place. Kotlin can check that a `when` expression handles every case.

```kotlin
sealed interface SaveResult {
    data class Saved(val id: Long) : SaveResult
    data class Invalid(val reason: String) : SaveResult
    data object StorageUnavailable : SaveResult
}

fun messageFor(result: SaveResult): String = when (result) {
    is SaveResult.Saved -> "Saved with id ${result.id}"
    is SaveResult.Invalid -> result.reason
    SaveResult.StorageUnavailable -> "Storage is temporarily unavailable"
}
```

This is useful for UI state, validation, and repository outcomes when the set of cases is known.

## Exceptions for exceptional failures

An exception can represent an operation that cannot proceed normally. Kotlin does not require callers to declare checked exceptions, so document what a function may throw and catch failures at a boundary that can respond appropriately.

```kotlin
fun parsePositiveId(text: String): Long {
    val value = text.toLongOrNull()
        ?: throw IllegalArgumentException("Id must be a number")
    require(value > 0) { "Id must be positive" }
    return value
}
```

Use `require` for invalid arguments and `check` for invalid object state. Do not use exceptions for ordinary control flow such as checking whether a list is empty.

## Return a result for expected failures

```kotlin
sealed interface FetchResult<out T> {
    data class Success<T>(val value: T) : FetchResult<T>
    data object Offline : FetchResult<Nothing>
    data class HttpFailure(val status: Int) : FetchResult<Nothing>
}
```

A result type makes known outcomes visible in the function signature. It can be preferable to exceptions for normal failures that the UI should handle differently.

## Catch narrowly and preserve cancellation

```kotlin
suspend fun safeLoad(): FetchResult<List<String>> = try {
    FetchResult.Success(api.load())
} catch (e: CancellationException) {
    throw e
} catch (e: IOException) {
    FetchResult.Offline
} catch (e: HttpException) {
    FetchResult.HttpFailure(e.code())
}
```

Do not catch `Throwable` or broad `Exception` unless you have a deliberate boundary policy. Coroutine cancellation must normally propagate so work can stop.

## Questions with answers

1. **When are sealed types useful?** When a value can be one of a finite known set of states or outcomes.
2. **What is a good use of `require`?** Rejecting an invalid function argument.
3. **Should an empty list be handled by throwing an exception?** Usually no. It is an ordinary result and can be represented directly.
4. **Why catch specific exceptions?** It lets the caller handle expected failures while allowing unknown programming defects to surface.
5. **What should happen to `CancellationException` in a coroutine?** Rethrow it so structured cancellation is preserved.

## Solved exercises

1. **A form may be valid or invalid. Model both.** Use a sealed result such as `Valid(value)` and `Invalid(fieldErrors)`.
2. **A required ID argument is zero.** `require(id > 0)` is appropriate if zero is outside the function contract.
3. **An API request can fail due to I/O or HTTP status.** Catch `IOException` and the HTTP exception separately, then map them to distinct result cases.
4. **A catch-all turns every failure into an empty list.** Replace it with narrow handling and preserve cancellation; do not disguise programming bugs as successful empty data.

## Solved coding challenge: exhaustive login outcome

```kotlin
sealed interface LoginResult {
    data class Success(val userId: String) : LoginResult
    data object InvalidCredentials : LoginResult
    data object Offline : LoginResult
    data class Unexpected(val message: String) : LoginResult
}

fun loginMessage(result: LoginResult): String = when (result) {
    is LoginResult.Success -> "Signed in"
    LoginResult.InvalidCredentials -> "Check your sign-in details"
    LoginResult.Offline -> "Connect to the internet and retry"
    is LoginResult.Unexpected -> "Something went wrong"
}
```

The exhaustive `when` ensures each expected state has a UI response. The internal `Unexpected` message should not be shown directly if it contains sensitive diagnostic details.

## Chapter recap

Use sealed models for finite expected states and exceptions for exceptional failures or violated contracts. Catch errors at meaningful boundaries, handle specific cases, and preserve coroutine cancellation.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
