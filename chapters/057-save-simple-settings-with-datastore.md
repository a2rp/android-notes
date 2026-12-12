# Chapter 057 - Save Simple Settings with DataStore

## What belongs in DataStore?

DataStore is a storage option for small settings and preferences, such as whether a hint was dismissed, the selected theme, or a user's preferred sort order. It stores data asynchronously and exposes updates as a Flow.

For structured records with queries and relationships, a database is usually more suitable. Do not put large collections or complex relational data into a preferences store.

## Preferences DataStore concept

A preferences store uses typed keys:

```kotlin
private val THEME_MODE = stringPreferencesKey("theme_mode")
```

A repository can expose a Flow of settings and update them with an edit transaction:

```kotlin
class SettingsRepository(private val dataStore: DataStore<Preferences>) {
    val themeMode: Flow<String> = dataStore.data.map { preferences ->
        preferences[THEME_MODE] ?: "system"
    }

    suspend fun setThemeMode(mode: String) {
        dataStore.edit { preferences ->
            preferences[THEME_MODE] = mode
        }
    }
}
```

This example assumes the DataStore dependency and imports are configured. Keep DataStore access behind a repository instead of reading it directly from many composables.

## Handle errors and defaults

Choose a sensible default when a key is absent. Handle read errors according to the app's requirements, and avoid hiding serious storage failures without a recovery path.

A preference value should be validated when read if older app versions or migrations may have written unexpected values.

## Flow and UI state

A ViewModel can map settings to screen state and the UI can collect that state lifecycle-aware. Do not block the main thread waiting for a preference read. DataStore is designed for asynchronous access.

## When a database is better

Use a database when you need many records, filtering, sorting, relationships, or transactions across structured data. A preference store is suited to simple key-value settings.

## Questions with solved answers

### 1. What kind of data fits Preferences DataStore?

Small key-value settings such as a theme choice or sort order.

### 2. Should a large list of user records be stored as one preference value?

Usually no. Use a database designed for structured records and queries.

### 3. How does DataStore expose changes?

Asynchronous data streams, commonly represented with Flow.

### 4. Where should UI code read settings from?

Through a repository or state holder that exposes observable UI state.

### 5. What should happen when a preference key has no value yet?

Use an intentional default that matches the product behavior.

## Exercises with solutions

### Exercise 1: Pick a storage mechanism

Where should the user's preferred dark theme mode be stored?

**Solution:** A small preference such as theme mode is a good fit for DataStore.

### Exercise 2: Store a sort option

Define a string key for a task sort setting.

**Solution:**

```kotlin
private val TASK_SORT = stringPreferencesKey("task_sort")
```

Validate the value against supported sort choices when reading it.

### Exercise 3: Choose between DataStore and Room

The app has thousands of editable task records with dates and filters. Which storage is more suitable?

**Solution:** A database such as Room is more appropriate because the app needs structured records and queries.

### Exercise 4: Avoid blocking UI

Why should the Activity not call a blocking function to read preferences on the main thread?

**Solution:** Blocking the main thread can freeze the interface. Collect the asynchronous Flow through a state holder.

## Coding challenge: Store a study reminder setting

### Task

Define the repository operations needed to save a Boolean `reminders_enabled` preference and observe it with a default value of false.

### Solved answer

```kotlin
private val REMINDERS_ENABLED = booleanPreferencesKey("reminders_enabled")

class ReminderSettingsRepository(
    private val dataStore: DataStore<Preferences>
) {
    val remindersEnabled: Flow<Boolean> = dataStore.data.map { preferences ->
        preferences[REMINDERS_ENABLED] ?: false
    }

    suspend fun setRemindersEnabled(enabled: Boolean) {
        dataStore.edit { preferences ->
            preferences[REMINDERS_ENABLED] = enabled
        }
    }
}
```

A ViewModel can expose this Flow as screen state and call the suspend setter in a lifecycle-aware coroutine. The UI should not own the storage details.

## Chapter recap

- DataStore fits small asynchronous settings and preferences.
- Provide defaults and validate values.
- Keep storage behind a repository and expose observable state.
- Use a database for structured records and richer queries.
- Avoid blocking the main thread during persistence operations.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
