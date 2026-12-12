# Chapter 029 - Handle Configuration Changes and Saved State

## Why a screen can be recreated

Android may recreate an Activity or UI when configuration changes, such as rotation, window resizing, locale changes, or system theme changes. The old screen object may be removed and a new one created. Process death can also occur when the system needs resources.

A screen should be rendered from state that can be restored or reloaded. Do not rely on a single Activity field to hold the only copy of important user work.

## Three different kinds of state

1. **Ephemeral UI state**: a menu is open or a checkbox is temporarily selected.
2. **Restorable screen state**: a search query or selected item should survive a recreation.
3. **Durable app data**: saved notes must survive app restarts and process death.

Choose a mechanism based on the requirement. Saved UI state is not a replacement for a database.

## Compose state and `remember`

`remember` keeps a value while the composable remains in the composition:

```kotlin
@Composable
fun ExpandableNote() {
    var expanded by remember { mutableStateOf(false) }
    // UI can read and update expanded
}
```

If the composable leaves and is recreated, ordinary `remember` state may be lost. Use a saveable state mechanism for small values that should survive configuration recreation.

## `rememberSaveable`

```kotlin
@Composable
fun SearchBox() {
    var query by rememberSaveable { mutableStateOf("") }
    TextField(value = query, onValueChange = { query = it })
}
```

`rememberSaveable` can preserve supported small values through Activity recreation by saving them in the saved-state mechanism. Do not save large data collections or secrets this way. Reload durable data from the repository.

## ViewModel and saved state

A ViewModel can hold screen state across common configuration changes. A `SavedStateHandle` can preserve small values such as an item ID or search query so they can be restored after process recreation when supported by the lifecycle flow.

Illustrative example:

```kotlin
class SearchViewModel(private val savedState: SavedStateHandle) : ViewModel() {
    var query: String
        get() = savedState["query"] ?: ""
        set(value) { savedState["query"] = value }
}
```

The ViewModel should not keep an Activity reference. Database records should still be loaded from a repository.

## Durable storage

If the user creates a note and expects it to remain next week, save it in durable storage. A database is appropriate for structured records; files can fit other data. The UI can save through a repository and reload when needed.

For a search query, saved UI state may be enough. For search results, it is often better to store the query and reload results rather than serialize a large result list into saved state.

## Handle process recreation

Do not depend on `onDestroy` to save critical data. The system may terminate a process without giving the app a final callback. Persist important user changes when they happen or use reliable application data flows.

Example decision:

| Value | Restore with |
|---|---|
| Expanded menu flag | `remember` or `rememberSaveable`, depending on desired behavior |
| Search query | `rememberSaveable` or `SavedStateHandle` |
| Selected record ID | Saved state, then reload record |
| User-created note | Database or file through repository |
| Access token | Secure authentication storage, not UI saved state |

## Questions with solved answers

### 1. What can trigger configuration recreation?

Rotation, resizing, locale changes, and other configuration changes can cause recreation.

### 2. What is the difference between `remember` and `rememberSaveable`?

`remember` retains state while the composable remains in composition. `rememberSaveable` can save supported small values through common recreation events.

### 3. Should a whole database result list be stored in saved instance state?

Usually no. Save a small query or identifier and reload durable data from the repository.

### 4. Does a ViewModel survive every process death?

No. It survives common configuration changes, but process death requires suitable saved state and durable persistence.

### 5. When should important user edits be persisted?

Persist them as part of the feature's reliable data flow, not only from a final lifecycle callback.

## Exercises with solutions

### Exercise 1: Save a small query

A search text field should retain its query when the device rotates. Which Compose API is a reasonable choice?

**Solution:** `rememberSaveable` for a small string query, or a ViewModel with saved state if the screen architecture requires it.

### Exercise 2: Persist a journal entry

A journal entry must remain after the app is closed and reopened. Is `rememberSaveable` enough?

**Solution:** No. Save the entry in durable storage, such as a database accessed through a repository.

### Exercise 3: Restore a selected record

What should be saved to restore a selected record without storing the full record in saved state?

**Solution:** Save a small stable identifier, then load the record from the repository.

### Exercise 4: Lifecycle save bug

Why is saving a user's only copy of a note in `onDestroy` unsafe?

**Solution:** Process termination may not invoke `onDestroy` in a reliable way, and lifecycle callbacks should not be the only persistence mechanism.

## Coding challenge: Restore a search screen

### Task

Design a search screen that retains the query after recreation but reloads results from a repository. Show pseudocode for the state flow.

### Solved answer

```text
Saved state contains the query string
When screen starts:
    read query from saved state
    if query is blank:
        show empty search state
    else:
        ask repository to search(query)
When user edits query:
    update saved query state
When user submits:
    set loading state
    load results from repository
    show results or a recoverable error
```

A small Compose query can be stored with `rememberSaveable`. A ViewModel can coordinate repository work and expose loading/success/error state. The result list is reloaded instead of placing a potentially large dataset into the saved-state bundle.

## Chapter recap

- UI instances can be recreated, and processes can be killed.
- Use state holders for UI and saved-state mechanisms for small restorable values.
- Persist durable user data in a database or file.
- Save identifiers or queries and reload large data.
- Do not depend on `onDestroy` as the only save mechanism.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
