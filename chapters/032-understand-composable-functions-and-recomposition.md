# Chapter 032 - Understand Composable Functions and Recomposition

## Composition describes the UI

When Compose runs composable functions, it builds a description of the interface called a composition. The UI is derived from the current input values and observable state. When relevant state changes, Compose can run affected composables again to update the description. This process is called recomposition.

Recomposition is normal. It is not the same as rebuilding the entire Android app or restarting the Activity.

## State drives visible output

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Hello, $name")
}
```

The function's output depends on `name`. If the caller supplies a new value, Compose can recompose the function and display the updated greeting.

A state example:

```kotlin
@Composable
fun LikeButton() {
    var liked by remember { mutableStateOf(false) }

    Button(onClick = { liked = !liked }) {
        Text(if (liked) "Liked" else "Like")
    }
}
```

The displayed label reads `liked`. Updating the state notifies Compose so it can update the UI.

## Recomposition can happen more than once

A composable can be recomposed whenever relevant state or parameters change. Do not rely on a composable body running exactly once. Keep composables focused on describing UI, and avoid performing one-time actions such as network calls directly in the body.

Risky idea:

```kotlin
@Composable
fun ProfileScreen() {
    // Do not start a new network request every time this body runs.
    Text("Profile")
}
```

Load data in a ViewModel or use an appropriate Compose effect for work tied to composition. A later chapter covers side effects in more depth.

## `remember` caches a value during composition

```kotlin
val formatted by remember(score) {
    mutableStateOf("Score: $score")
}
```

`remember` keeps a calculated value while the composable remains in the composition. Keys such as `score` tell Compose when a new calculation is needed. For simple derived values, a direct expression may be clearer:

```kotlin
val formatted = "Score: $score"
```

Do not add `remember` automatically to every value. Use it when it has a clear purpose.

## State must be observable

A plain mutable variable is not automatically observed by Compose:

```kotlin
var count = 0 // changing this alone does not notify Compose
```

Use Compose state or expose observable state from a state holder:

```kotlin
var count by remember { mutableIntStateOf(0) }
```

For screen-level state, a ViewModel may expose a StateFlow that the Compose UI collects with a lifecycle-aware collection API.

## Keep composables deterministic

A well-structured composable generally renders the same UI for the same inputs and state. This makes it easier to preview and test.

```kotlin
@Composable
fun ScoreLabel(score: Int) {
    Text(text = "Score: $score")
}
```

This composable receives its data and draws it. It does not secretly modify a global score or perform a network request.

## Questions with solved answers

### 1. What is recomposition?

It is the process of rerunning relevant composable functions to update the UI when observed state or inputs change.

### 2. Does recomposition restart the Activity?

No. It updates the Compose UI description and is not an Activity restart.

### 3. Should a network request run directly inside a composable body?

No. The body may run more than once. Put data loading in a state holder or a correctly scoped effect.

### 4. Does changing any Kotlin `var` trigger recomposition?

No. Compose must observe the state through Compose state or another observable state source.

### 5. Should `remember` be used for every derived value?

No. Use it only when caching is useful. A simple expression often needs no remembered state.

## Exercises with solutions

### Exercise 1: Identify observable state

Which declaration notifies Compose when changed?

```kotlin
var a = 0
var b by remember { mutableIntStateOf(0) }
```

**Solution:** `b` is Compose state. Changing `a` alone does not notify Compose.

### Exercise 2: Remove a hidden side effect

A composable starts a network request each time it is called. Where should the data-loading responsibility move?

**Solution:** Move it to a ViewModel or an appropriate effect with a deliberate key and lifecycle. Expose the result as observable UI state.

### Exercise 3: Determine output

If `Greeting(name = "Ira")` is rendered, what does it show?

**Solution:** `Hello, Ira`.

### Exercise 4: Choose a value strategy

A label is simply `"Items: $count"`. Does it need `remember`?

**Solution:** Usually no. It is a cheap derived string and can be calculated directly.

## Coding challenge: Build a reactive completion label

### Task

Create a composable that receives a completion count and total, then displays a completion label. It should handle a zero total without division by zero.

### Solved answer

```kotlin
@Composable
fun CompletionLabel(completed: Int, total: Int) {
    val percent = if (total <= 0) 0 else completed * 100 / total
    Text(text = "$completed of $total complete ($percent%)")
}
```

`CompletionLabel(completed = 2, total = 5)` displays `2 of 5 complete (40%)`. If total is zero, it displays a zero percent rather than dividing by zero. Since the composable receives current values as parameters, it naturally reflects updated values when recomposed.

## Chapter recap

- Compose derives UI from inputs and observable state.
- Recomposition is normal and can happen more than once.
- Keep composables focused on UI descriptions.
- Use observable state for values that should update the interface.
- Move long-running work to a state holder or properly scoped effect.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
