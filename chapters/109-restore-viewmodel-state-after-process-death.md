# Chapter 109 - Restore ViewModel State After Process Death

A ViewModel survives configuration changes, but Android can terminate the app process while it is in the background. When the app is recreated, the old ViewModel object is gone. Save only the small state needed to reconstruct the screen, and keep durable application data in a repository.

## Choose the right state holder

- `remember`: state for one composition lifetime.
- `rememberSaveable`: small UI state that can be saved and restored through supported recreation events.
- `SavedStateHandle`: small ViewModel state that should be restored after process recreation.
- Room or files: durable user data that must survive process death and app restarts.

Do not put large lists or complex database objects into a saved-state bundle. Store them durably and save only identifiers or lightweight filters.

## Use `SavedStateHandle`

```kotlin
class SearchViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val repository: SearchRepository
) : ViewModel() {
    val query = savedStateHandle.getStateFlow("query", "")

    fun updateQuery(value: String) {
        savedStateHandle["query"] = value
    }

    val results = query
        .debounce(300)
        .flatMapLatest { text -> repository.search(text) }
}
```

When the ViewModel is recreated, Android can restore the saved query. The result list is recomputed from the repository instead of saving every result into transient state.

## Save identifiers instead of objects

If a detail screen displays a record, save its ID. On recreation, load the record again and show loading, content, or not-found state. The repository remains the source of truth.

## State that is too large or sensitive

Saved state has size limits and may be included in system-managed state snapshots. Do not store secrets or large blobs there. Persist sensitive values using an appropriate protected storage design, and persist large user content in a database or file.

## Questions with answers

1. **Does a ViewModel survive process death?** No. A new ViewModel is created when the process restarts.
2. **What belongs in `SavedStateHandle`?** Small restorable screen inputs such as a query or selected item ID.
3. **Where should a large list of saved tasks live?** In durable storage such as Room.
4. **Why save an ID instead of a full object?** The repository can reload current data and saved state stays small.
5. **Should a password be placed in saved state?** No. Do not store secrets in transient UI restoration state.

## Solved exercises

1. **A search query should survive process recreation.** Store the string in `SavedStateHandle` and derive results from the repository.
2. **A selected article is 2 MB.** Save its identifier, not the entire object.
3. **A draft is important user content.** Persist it to a durable local data source, not only `rememberSaveable`.
4. **A detail ID restores but the database record was deleted.** Show a not-found state and provide a safe route back.

## Solved coding challenge: restore selected task

```kotlin
class TaskDetailViewModel(
    savedStateHandle: SavedStateHandle,
    repository: TaskRepository
) : ViewModel() {
    private val taskId: Long = checkNotNull(savedStateHandle["taskId"])
    val task = repository.observeTask(taskId)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), null)
}
```

The navigation setup must place `taskId` into the saved state handle. The task itself is reloaded from the repository, so the app can handle updates or deletion while it was stopped.

## Chapter recap

ViewModels handle configuration changes but not process death. Save lightweight screen inputs and IDs with saved state, and keep durable records in storage that can be reloaded.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
