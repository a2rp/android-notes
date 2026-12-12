# Chapter 038 - Handle Clicks and User Events

## Events describe user intent

An event is an action initiated by the user or system, such as tapping a button, changing a checkbox, typing text, or selecting a list item. UI components should report the event. A state holder or parent decides how the app responds and updates the source of truth.

```text
User taps -> UI sends event -> state holder handles it -> new state -> UI redraws
```

## Button clicks

```kotlin
@Composable
fun AddLessonButton(onAddLesson: () -> Unit) {
    Button(onClick = onAddLesson) {
        Text("Add lesson")
    }
}
```

The composable does not own navigation or persistence. Its caller provides the behavior. An empty lambda is useful only in previews or examples, not as a production action if it misleads users.

## Text input changes

Compose text fields are controlled by a value and a callback:

```kotlin
@Composable
fun SearchField(query: String, onQueryChange: (String) -> Unit) {
    TextField(
        value = query,
        onValueChange = onQueryChange,
        label = { Text("Search lessons") }
    )
}
```

The parent passes the current query and receives every new value. This makes the parent or ViewModel the source of truth.

## Checkboxes and selection events

```kotlin
@Composable
fun CompletionToggle(checked: Boolean, onCheckedChange: (Boolean) -> Unit) {
    Checkbox(checked = checked, onCheckedChange = onCheckedChange)
}
```

The control reports the new checked value. The state owner decides whether to accept it and then passes the updated state back.

## Model events explicitly

For larger screens, define event types that describe user intent:

```kotlin
sealed interface LessonEvent {
    data class QueryChanged(val query: String) : LessonEvent
    data class LessonSelected(val id: Long) : LessonEvent
    data object AddLessonClicked : LessonEvent
}
```

A ViewModel or reducer can handle these events. Explicit events are easier to test than UI code that directly modifies unrelated global values.

## Prevent duplicate submissions

If a save request takes time, disable the action or show progress while saving. The state holder should also guard against accidental duplicate requests where appropriate. Do not rely only on disabling a visual button to enforce a business rule.

```kotlin
Button(onClick = onSave, enabled = !isSaving) {
    Text(if (isSaving) "Saving..." else "Save")
}
```

## Accessibility and event input

A click should not be the only interaction path for essential information. Use semantic controls such as buttons, checkboxes, and text fields. Ensure keyboard, switch, and screen-reader users can perform the same actions. Avoid tiny touch targets and unclear icon-only actions.

## Questions with solved answers

### 1. What should a UI callback communicate?

It should communicate the event or user intent, such as add lesson, query changed, or item selected.

### 2. Who should own the source of truth for screen data?

A parent state holder or ViewModel should own it. The UI displays the values it receives and reports events.

### 3. What is the role of `onValueChange` in a TextField?

It reports the updated text to the state owner.

### 4. Is disabling a save button enough to prevent duplicate backend writes?

Not always. The state holder or service layer may also need to guard against duplicates.

### 5. Why use semantic controls?

They provide expected behavior and accessible meaning to assistive technologies and other input methods.

## Exercises with solutions

### Exercise 1: Report a tap

Create a button composable that reports an `onDelete` callback.

**Solution:**

```kotlin
@Composable
fun DeleteButton(onDelete: () -> Unit) {
    Button(onClick = onDelete) { Text("Delete") }
}
```

### Exercise 2: Report text updates

Write a search TextField with a string value and a callback.

**Solution:**

```kotlin
TextField(value = query, onValueChange = onQueryChange)
```

### Exercise 3: Model a selection event

Create an event type for selecting a lesson with a numeric ID.

**Solution:**

```kotlin
data class LessonSelected(val id: Long)
```

It can be a nested event in a sealed interface for a larger event model.

### Exercise 4: Show save progress

How should the UI behave while `isSaving` is true?

**Solution:** Show a saving label or progress indicator and prevent duplicate activation by disabling the button, while the state holder also controls duplicate operations.

## Coding challenge: Handle a lesson search

### Task

Write a minimal state holder with a query and a list of lessons. Implement `onQueryChanged` so it updates the query and returns matching lesson titles, ignoring case.

### Solved answer

```kotlin
class LessonSearchState(private val allLessons: List<String>) {
    var query: String = ""
        private set

    fun onQueryChanged(newQuery: String): List<String> {
        query = newQuery
        val normalized = newQuery.trim()
        if (normalized.isEmpty()) return allLessons
        return allLessons.filter { title ->
            title.contains(normalized, ignoreCase = true)
        }
    }
}

fun main() {
    val search = LessonSearchState(listOf("Kotlin basics", "Compose layouts", "State"))
    println(search.onQueryChanged("compose"))
}
```

Expected output:

```text
[Compose layouts]
```

In an Android app, expose query and results through observable UI state so Compose updates when the query changes.

## Chapter recap

- UI events report user intent.
- Keep state ownership outside small reusable controls.
- Text fields and toggles report new values through callbacks.
- Model complex events explicitly for testability.
- Provide accessible controls and guard important actions against duplication.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
