# Chapter 039 - Model UI State in Compose

## UI is a function of state

State is information that can change and affect what the user sees. Examples include a search query, selected tab, loaded list, loading flag, and error message.

A useful model is:

```text
current state + user event -> updated state -> rendered UI
```

Compose observes state values read by composables. When observed state changes, Compose recomposes the parts that depend on it.

## Create local Compose state

```kotlin
@Composable
fun ExpandableDetails() {
    var expanded by remember { mutableStateOf(false) }

    Column {
        Button(onClick = { expanded = !expanded }) {
            Text(if (expanded) "Hide" else "Show")
        }
        if (expanded) Text("More information")
    }
}
```

`mutableStateOf` creates observable state. `remember` keeps it while the composable remains in composition. The delegated `by` syntax lets the code read and update the value directly.

## Choose state types

For a Boolean or integer, specialized state helpers can be used:

```kotlin
var count by remember { mutableIntStateOf(0) }
var enabled by remember { mutableStateOf(true) }
```

For a list, prefer immutable values held in observable state and replace the list when it changes:

```kotlin
var names by remember { mutableStateOf(listOf("Asha")) }
names = names + "Ravi"
```

Mutating an ordinary mutable list in place may not notify Compose that it needs to update. Keep UI-observed state observable and update it through the state holder.

## Model related values together

If several fields represent one screen status, group them into a model:

```kotlin
data class SearchUiState(
    val query: String = "",
    val isLoading: Boolean = false,
    val results: List<String> = emptyList(),
    val error: String? = null
)
```

This makes the screen contract explicit. Avoid unrelated Boolean flags that allow impossible combinations such as loading and error both being true without a defined meaning. A sealed state type can make mutually exclusive states clearer.

## Keep state at the right scope

- A menu expansion flag may belong inside a composable.
- A form's draft state may belong in a screen-level state holder.
- Data shared across screens may belong in a repository or app-level model.
- User data that must survive restarts belongs in persistent storage.

Do not move every small Boolean to a database. Do not keep durable user content only in `remember` state.

## State reads and recomposition

Only composables that read a changed state need to update. Keep state close to the UI that uses it unless multiple parts genuinely need it. Smaller state ownership can limit unnecessary updates and simplify reasoning.

## Questions with solved answers

### 1. What is UI state?

It is changing information that determines what the interface displays or enables.

### 2. What causes recomposition?

A change to observable state or input parameters read by a composable can trigger recomposition.

### 3. Does a plain mutable list automatically notify Compose after an in-place change?

No. Use observable state and replace or update it through a state-aware mechanism.

### 4. Where should a small menu-open flag live?

Often as local Compose state, if no other part of the app needs it and it does not need durable persistence.

### 5. Where should saved profile data live?

In durable storage accessed through a repository, with screen state exposing the data to the UI.

## Exercises with solutions

### Exercise 1: Toggle a hint

Create a Boolean state that shows a hint after a button is tapped.

**Solution:**

```kotlin
var showHint by remember { mutableStateOf(false) }
Button(onClick = { showHint = true }) { Text("Show hint") }
if (showHint) Text("Read one small section at a time")
```

### Exercise 2: Update a list observably

Append `"Navigation"` to a remembered list of topics.

**Solution:**

```kotlin
var topics by remember { mutableStateOf(listOf("Compose")) }
topics = topics + "Navigation"
```

### Exercise 3: Group screen state

Name four fields for a search screen that can load results and show an error.

**Solution:** Query, loading flag, result list, and nullable error message. A `SearchUiState` data class can group them.

### Exercise 4: Select state lifetime

A saved task must remain when the app is restarted. Is local `remember` enough?

**Solution:** No. Save the task through persistent storage and expose its current screen representation through observable state.

## Coding challenge: Create a counter with a limit

### Task

Build a composable counter that starts at zero, never goes below zero, and never exceeds five. Show a message when the limit is reached.

### Solved answer

```kotlin
@Composable
fun LimitedCounter() {
    var count by remember { mutableIntStateOf(0) }

    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Text("Count: $count")
        Button(
            onClick = { if (count < 5) count++ },
            enabled = count < 5
        ) {
            Text("Add")
        }
        if (count == 5) Text("Maximum reached")
    }
}
```

The state is a Compose-observed integer. The event handler enforces the upper bound, and the enabled state gives the user feedback that no further increment is available.

## Chapter recap

- UI state determines what a composable renders.
- Use observable state rather than plain mutable values for UI changes.
- Keep state near its consumers and group related screen fields.
- Choose local, saved, or persistent state according to its lifetime.
- Define valid states so loading, error, and success behavior stays understandable.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
