# Chapter 113 - Design an Offline-first Android App

An offline-first app keeps its core experience usable without a reliable network. It can show local data immediately, accept suitable changes while offline, and synchronize when connectivity returns. Network availability is temporary, so the local experience should not be only an error screen.

## Use the local source of truth

A repository coordinates local and remote sources. For user-facing reads, screens observe local data. A successful network refresh updates the local database, which then emits new values to the UI.

```text
Screen -> ViewModel -> Repository -> Room Flow -> UI
                              |
                              +-> API refresh -> update Room
```

The UI does not choose between two competing lists from network and database. It observes one stable local source, while the repository refreshes it.

## Repository example

```kotlin
class LessonRepository(
    private val dao: LessonDao,
    private val api: LessonApi
) {
    fun observeLessons(): Flow<List<Lesson>> =
        dao.observeAll().map { rows -> rows.map { it.toDomain() } }

    suspend fun refresh(): Result<Unit> = runCatching {
        val remote = api.getLessons()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}
```

Handle expected refresh failures without deleting cached data. The UI can show saved lessons and a message that refreshing failed.

## Decide what works offline

List the app's core actions. Reading saved lessons may work offline. Signing in for a new session might require a network. Adding a note can be saved locally and synced later. A bank transfer may need to be online and confirmed by the server.

Do not promise that every action works offline. Explain which data is saved locally, which may be stale, and what happens to pending changes.

## Freshness and refresh strategy

Refresh on meaningful events, such as opening a screen, an explicit swipe-to-refresh, or a scheduled background opportunity. Avoid refreshing on every recomposition. Consider data age, network constraints, and battery.

If freshness matters, store a last-updated timestamp and show it clearly. A refresh can fail even while old data remains useful.

## Questions with answers

1. **What does offline-first mean?** Core app behavior remains useful without reliable connectivity, usually by reading from local storage.
2. **Where should UI reads come from in an offline-first repository?** The local source of truth, commonly Room.
3. **What should a successful network refresh do?** Update local storage so observers receive the new state.
4. **Should failed refresh erase cached content?** No, unless a deliberate product rule requires it.
5. **Does offline-first mean every operation can always succeed offline?** No. Some operations still require online confirmation.

## Solved exercises

1. **A news list is blank until the API responds.** Persist fetched articles and render the local Flow immediately.
2. **Refreshing fails but a cached list exists.** Keep showing it and display a non-blocking refresh error.
3. **A checkout requires an online server decision.** Keep that operation online-only and clearly explain when it is unavailable.
4. **A refresh starts after every recomposition.** Trigger it from a ViewModel action or controlled lifecycle event instead.

## Solved coding challenge: cache-first lesson screen

```kotlin
class LessonListViewModel(private val repository: LessonRepository) : ViewModel() {
    val lessons = repository.observeLessons()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    private val _refreshError = MutableStateFlow<String?>(null)
    val refreshError = _refreshError.asStateFlow()

    fun refresh() = viewModelScope.launch {
        repository.refresh()
            .onSuccess { _refreshError.value = null }
            .onFailure { _refreshError.value = "Saved lessons are shown. Refresh failed." }
    }
}
```

The list remains sourced from the local database while refresh runs. On failure the message does not replace the cached items. Production code should classify errors and may expose last-refresh time and loading state.

## Chapter recap

An offline-first design starts with local reads and a repository that synchronizes remote updates into local storage. Define which writes can be queued, which require online confirmation, and how stale data is communicated.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
