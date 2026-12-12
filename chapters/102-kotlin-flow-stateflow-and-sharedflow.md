# Chapter 102 - Work with Kotlin Flow, StateFlow, and SharedFlow

A Flow can emit values asynchronously over time. It is useful for Room queries, search input, and other changing data. Understanding cold and hot streams helps prevent duplicate work and missed UI updates.

## Cold Flow

A regular `flow {}` is cold. Its code starts separately for each collector.

```kotlin
fun numbers(): Flow<Int> = flow {
    emit(1)
    delay(100)
    emit(2)
}
```

Nothing happens until collection begins. Two collectors normally run the flow body twice unless the upstream is shared or cached.

## Transform and combine values

```kotlin
val titles: Flow<List<String>> = dao.observeLessons()
    .map { rows -> rows.map { it.title } }
    .distinctUntilChanged()
```

Common operators include `map`, `filter`, `combine`, `flatMapLatest`, `catch`, and `onEach`. `flatMapLatest` cancels an older inner flow when a newer input arrives, which is useful for search.

```kotlin
val searchResults = searchText
    .debounce(300)
    .mapLatest { query -> repository.search(query.trim()) }
```

## StateFlow for current state

`StateFlow` is hot and always has a current value. New collectors immediately receive the latest value.

```kotlin
private val _state = MutableStateFlow(ScreenState())
val state: StateFlow<ScreenState> = _state.asStateFlow()

fun setLoading() {
    _state.update { it.copy(isLoading = true) }
}
```

Use immutable state values and update them atomically. A ViewModel can expose `StateFlow` to the UI, which collects it lifecycle-awarely.

## SharedFlow for events

`SharedFlow` broadcasts values to active collectors and can be configured with replay and buffer behavior. It is suitable for events that should be observed by multiple active consumers. Be careful with one-time UI events: if there are no collectors, a non-replayed event may be lost. For important state, represent it in `StateFlow` instead of relying on a transient event.

## Convert cold Flow to shared state

```kotlin
val lessons: StateFlow<List<Lesson>> = repository.observeLessons()
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = emptyList()
    )
```

`stateIn` shares one upstream collection and exposes its latest value. `WhileSubscribed` starts collection when there is a subscriber and stops it after the grace period.

## Errors and cancellation

Use `catch` to map expected upstream failures, but remember it does not catch downstream collector exceptions. Flow cancellation should propagate. Do not convert cancellation into a normal empty result.

## Questions with answers

1. **When does a cold Flow start?** When collected.
2. **What is special about StateFlow?** It is hot and always holds a current value for new collectors.
3. **What can SharedFlow do that StateFlow does not?** It can broadcast events without requiring a current state value and has configurable replay/buffering.
4. **What does `mapLatest` do?** It cancels the previous transformation when a newer upstream value arrives.
5. **Why use `stateIn` in a ViewModel?** To share upstream work and expose a current screen state.

## Solved exercises

1. **Convert each database row to its title.** Use `.map { rows -> rows.map { it.title } }`.
2. **Ignore repeated identical values.** Add `distinctUntilChanged()` where equality expresses the intended behavior.
3. **Search should use only the latest typed query.** Apply `debounce()` and `mapLatest()`.
4. **A screen needs a current loading flag.** Put it in a `StateFlow` state object.
5. **A one-time navigation event disappears when no collector exists.** Decide whether it should be durable state or configure event delivery intentionally; do not assume an unbuffered SharedFlow stores it.

## Solved coding challenge: combine tasks and filter

```kotlin
class TaskViewModel(repository: TaskRepository) : ViewModel() {
    private val query = MutableStateFlow("")

    val visibleTasks: StateFlow<List<Task>> = combine(
        repository.observeTasks(), query
    ) { tasks, text ->
        val cleaned = text.trim()
        if (cleaned.isEmpty()) tasks
        else tasks.filter { it.title.contains(cleaned, ignoreCase = true) }
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun search(text: String) {
        query.value = text
    }
}
```

The output recalculates when either the task list or query changes. A larger data set should filter in the database or use paging instead of loading every row into memory.

## Chapter recap

Cold Flow starts per collector. StateFlow represents current state, while SharedFlow broadcasts values with configured replay and buffering. Use operators to transform streams, share work intentionally, collect with lifecycle awareness, and preserve cancellation.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
