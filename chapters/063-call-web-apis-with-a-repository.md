# Chapter 063 - Call Web APIs with a Repository

An Android app should keep network details out of composables. A common path is: screen observes a ViewModel, ViewModel asks a repository, and the repository coordinates an API client and optional local storage.

## Layer responsibilities

- **API service:** describes remote operations such as loading lessons.
- **Repository:** coordinates sources, maps errors, and exposes app-friendly results.
- **ViewModel:** turns repository results into screen state.
- **Composable:** displays state and forwards user actions.

This separation makes the UI easier to test and lets the app replace a remote source without rewriting screens.

## Describe an API service

With a Retrofit-style client:

```kotlin
interface LessonApi {
    @GET("lessons")
    suspend fun getLessons(): List<LessonDto>

    @GET("lessons/{id}")
    suspend fun getLesson(@Path("id") id: Int): LessonDto
}
```

A service method uses `suspend` because a network request may take time. The HTTP client and converter are configured once and reused. Avoid creating a new client for every request.

## Represent outcomes

```kotlin
sealed interface LoadResult<out T> {
    data class Success<T>(val value: T) : LoadResult<T>
    data class Failure(val message: String) : LoadResult<Nothing>
}
```

A result type makes success and failure explicit. In a larger app, failures can use distinct types such as offline, unauthorized, not found, and server error instead of only a message.

## Repository example

```kotlin
class LessonRepository(private val api: LessonApi) {
    suspend fun loadLessons(): LoadResult<List<LessonDto>> = try {
        LoadResult.Success(api.getLessons())
    } catch (e: IOException) {
        LoadResult.Failure("Check your connection and try again.")
    } catch (e: HttpException) {
        LoadResult.Failure("The service could not load lessons.")
    }
}
```

Catch failures that the app can meaningfully handle. Avoid catching every `Throwable`, which can hide programming errors and cancellation. Coroutine cancellation should normally propagate.

## ViewModel and screen state

```kotlin
data class LessonsUiState(
    val isLoading: Boolean = false,
    val lessons: List<LessonDto> = emptyList(),
    val error: String? = null
)

class LessonsViewModel(private val repository: LessonRepository) : ViewModel() {
    private val _state = MutableStateFlow(LessonsUiState())
    val state: StateFlow<LessonsUiState> = _state.asStateFlow()

    fun refresh() = viewModelScope.launch {
        _state.value = LessonsUiState(isLoading = true)
        when (val result = repository.loadLessons()) {
            is LoadResult.Success -> _state.value = LessonsUiState(lessons = result.value)
            is LoadResult.Failure -> _state.value = LessonsUiState(error = result.message)
        }
    }
}
```

The screen collects `state` lifecycle-awarely and renders loading, data, empty, or error content. A refresh button can call `refresh()` again.

## Avoid duplicate requests

Create and reuse a single API client. Trigger loading from a clear lifecycle or user action, and avoid starting requests during every recomposition. If a request is repeated, use cancellation, caching, or deduplication as appropriate.

## Questions with answers

1. **Which layer should know HTTP endpoint paths?** The API service or data source.
2. **Should composables call Retrofit directly?** No. They should render state and send events to a ViewModel or another UI controller.
3. **Why return an explicit result type?** Callers must handle success and failure visibly.
4. **Should cancellation be converted to a generic error?** Usually no. Cancellation is part of coroutine control flow and should propagate.
5. **Why reuse an HTTP client?** It reuses connections and avoids repeated setup overhead.

## Solved exercises

1. **Add an API call to load a lesson by ID.**

   ```kotlin
   @GET("lessons/{id}")
   suspend fun getLesson(@Path("id") id: Int): LessonDto
   ```

2. **Where should a screen's loading flag live?** In the ViewModel's UI state.
3. **What should happen on an I/O failure?** Return a recoverable connection error and let the user retry.
4. **A recomposition makes the same request repeatedly. Name a fix.** Start the request in a ViewModel event or lifecycle-aware effect rather than directly in the composable body.

## Solved coding challenge: load and refresh lessons

```kotlin
class LessonListViewModel(private val repository: LessonRepository) : ViewModel() {
    private val _state = MutableStateFlow(LessonsUiState())
    val state = _state.asStateFlow()

    init { refresh() }

    fun refresh() {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true, error = null) }
            when (val result = repository.loadLessons()) {
                is LoadResult.Success -> _state.value = LessonsUiState(lessons = result.value)
                is LoadResult.Failure -> _state.value = LessonsUiState(error = result.message)
            }
        }
    }
}
```

This solution exposes an observable state and supports retry. A production version should also distinguish an empty successful list from a failed request and may preserve old data while refreshing.

## Chapter recap

Keep remote calls in a data layer. Repositories translate network outcomes into app results, ViewModels expose screen state, and composables render it. Reuse clients, handle expected errors, and let coroutine cancellation work normally.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
