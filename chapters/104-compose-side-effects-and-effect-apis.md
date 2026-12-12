# Chapter 104 - Use Jetpack Compose Side Effects

Composable functions should describe UI from current state. They may run many times, so launching a request, registering a listener, or changing an external object directly in the function body can repeat unexpectedly. Compose effect APIs connect those operations to composition and lifecycle.

## `LaunchedEffect`

Use `LaunchedEffect` for coroutine work tied to a composable. It starts when the composable enters composition, restarts when its keys change, and is cancelled when it leaves.

```kotlin
@Composable
fun LessonScreen(lessonId: Int, viewModel: LessonViewModel) {
    LaunchedEffect(lessonId) {
        viewModel.loadLesson(lessonId)
    }
}
```

Choose stable keys. If `lessonId` changes, the previous effect is cancelled and a new one starts. Do not use a changing object as a key unless restarting is intended.

## `rememberCoroutineScope`

Use a remembered scope to launch a coroutine in response to an event, such as a button click, when the work belongs to the composable.

```kotlin
@Composable
fun MessageButton(snackbarHostState: SnackbarHostState) {
    val scope = rememberCoroutineScope()
    Button(onClick = {
        scope.launch { snackbarHostState.showSnackbar("Saved") }
    }) { Text("Show message") }
}
```

For business operations, prefer forwarding the event to a ViewModel instead of placing app logic in the composable.

## `DisposableEffect`

Use it to register something that needs matching cleanup, such as a listener.

```kotlin
@Composable
fun ObserveLifecycle(onResume: () -> Unit) {
    val owner = LocalLifecycleOwner.current
    DisposableEffect(owner) {
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_RESUME) onResume()
        }
        owner.lifecycle.addObserver(observer)
        onDispose { owner.lifecycle.removeObserver(observer) }
    }
}
```

The cleanup runs when the key changes or the composable leaves composition. Keep callbacks current with `rememberUpdatedState` when the effect should not restart just because a callback instance changed.

## `SideEffect` and `rememberUpdatedState`

`SideEffect` runs after a successful recomposition to publish Compose state to an object that is not managed by Compose. It should be quick and synchronous.

```kotlin
val currentOnTimeout by rememberUpdatedState(onTimeout)
LaunchedEffect(Unit) {
    delay(timeoutMillis)
    currentOnTimeout()
}
```

`rememberUpdatedState` lets a long-lived effect call the latest callback without restarting its timer.

## `produceState`

Use `produceState` to adapt an external asynchronous source into Compose `State`. Its producer is cancelled when the composable leaves composition or a key changes.

```kotlin
@Composable
fun rememberRemoteTitle(id: String, repository: TitleRepository): State<String?> =
    produceState<String?>(initialValue = null, id, repository) {
        value = repository.loadTitle(id)
    }
```

For larger app data flows, prefer ViewModel state and lifecycle-aware collection. `produceState` is useful for a focused adapter.

## Avoid common mistakes

- Do not make network calls directly in the composable body.
- Do not use `LaunchedEffect(true)` as a shortcut without considering its lifetime.
- Do not register listeners without a cleanup path.
- Do not use side effects to mutate Compose state synchronously during composition.
- Do not let stale captured callbacks run after their value changes.

## Questions with answers

1. **When does `LaunchedEffect(key)` restart?** When its key changes, or when it enters composition after being absent.
2. **What must `DisposableEffect` provide?** Cleanup in `onDispose` for resources or listeners it registers.
3. **When is `rememberCoroutineScope` useful?** Launching composition-scoped coroutine work in response to an event.
4. **Why use `rememberUpdatedState`?** A long-lived effect can access a latest callback or value without restarting.
5. **Should the composable body itself start an API request?** No. Use a lifecycle-aware effect or, commonly, forward the event to a ViewModel.

## Solved exercises

1. **Load a screen whenever its `userId` changes.** Use `LaunchedEffect(userId)` and call the ViewModel or state holder.
2. **Add a lifecycle observer.** Register it inside `DisposableEffect(owner)` and remove it in `onDispose`.
3. **A snackbar should appear after a button tap.** Use `rememberCoroutineScope` in the click handler or expose a one-time UI action through the app's chosen event design.
4. **A timeout callback changes while a timer runs.** Keep the effect stable and read the latest callback via `rememberUpdatedState`.

## Solved coding challenge: lifecycle-safe listener

```kotlin
@Composable
fun ConnectivityObserver(
    monitor: ConnectivityMonitor,
    onChanged: (Boolean) -> Unit
) {
    val latestCallback by rememberUpdatedState(onChanged)

    DisposableEffect(monitor) {
        val listener: (Boolean) -> Unit = { connected -> latestCallback(connected) }
        monitor.addListener(listener)
        onDispose { monitor.removeListener(listener) }
    }
}
```

The listener is registered once for the current monitor and removed when the monitor changes or the composable leaves composition. The wrapper reads the latest callback without registering repeatedly.

## Chapter recap

Compose effects provide controlled lifetimes for asynchronous work and external resources. Pick the effect based on ownership, key it deliberately, clean up registrations, and keep business logic in the ViewModel or data layer.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
