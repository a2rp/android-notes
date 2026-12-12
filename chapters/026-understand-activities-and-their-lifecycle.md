# Chapter 026 - Understand Activities and Their Lifecycle

## What an Activity represents

An Activity is an Android component that hosts a user-facing interaction. It receives lifecycle callbacks as Android creates, displays, pauses, stops, or destroys its instance. The app should respond to these transitions instead of assuming the screen remains active forever.

A modern app may use a single Activity to host several destinations. An Activity is a platform component, while a screen composable or fragment is a UI building block hosted within the app.

## Lifecycle stages

A simplified Activity lifecycle is:

```text
onCreate -> onStart -> onResume -> onPause -> onStop -> onDestroy
```

- **`onCreate`**: initialize the Activity and connect its UI.
- **`onStart`**: the Activity is becoming visible.
- **`onResume`**: it is in the foreground and ready for interaction.
- **`onPause`**: it is losing focus, perhaps because a dialog or another Activity appears.
- **`onStop`**: it is no longer visible.
- **`onDestroy`**: the instance is being removed.

Not every transition follows one simple path. Android may recreate an Activity after a configuration change, and process death may occur without a final callback. Do not use lifecycle callbacks as the only persistence mechanism.

## Initialize UI in `onCreate`

A simplified Activity example:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            WelcomeScreen()
        }
    }
}
```

`super.onCreate` lets the base class perform its initialization. `setContent` hosts a Compose interface. Real projects may wrap the screen in a theme and use a ViewModel.

## Visible is not the same as foreground

An Activity can be visible but not focused, for example when a translucent system window appears. `onPause` is a signal to pause foreground-only interactions. `onStop` indicates the Activity is no longer visible. Avoid treating `onPause` as a guaranteed save-to-disk moment because it should complete quickly.

## Keep state outside a fragile instance

The Activity instance can be recreated. Keep state at the scope that matches its lifetime:

- short UI state can live in Compose state;
- screen-level state can live in a ViewModel;
- small saved state can use a saved-state mechanism;
- durable user data belongs in persistent storage such as a database or file.

Example: a selected tab can be UI or saved screen state. A user's saved notes should be persisted independently of the Activity lifecycle.

## Avoid lifecycle leaks

A long-lived singleton should not retain an Activity reference because the Activity may be destroyed while the singleton remains. Use an application context only for operations that truly need a context independent of a screen, and use lifecycle-aware APIs for UI work.

Remove listeners or observers when their lifecycle owner ends, or use lifecycle-aware observation so subscriptions do not outlive their intended owner.

## Configuration changes

Rotation, window resizing, locale changes, and other configuration updates can recreate UI components. Design the interface to render from state so it can be rebuilt consistently. Chapter 029 covers configuration changes and saved state in more depth.

## Questions with solved answers

### 1. What is `onCreate` commonly used for?

It is commonly used to initialize the Activity and connect its UI.

### 2. What does `onResume` indicate?

The Activity is in the foreground and ready for user interaction.

### 3. Is `onPause` a safe place for a long database write?

No. Lifecycle callbacks should finish quickly. Use appropriate background and persistence mechanisms rather than blocking the callback.

### 4. Does every app screen need an Activity?

No. One Activity can host multiple screens or destinations.

### 5. What data belongs in persistent storage?

Data that must survive app restarts or process death, such as saved user notes.

## Exercises with solutions

### Exercise 1: Identify the visible stage

Which callback is associated with an Activity becoming visible?

**Solution:** `onStart` is called as the Activity becomes visible. `onResume` follows when it is ready for interaction.

### Exercise 2: Choose storage scope

Where should a user's saved journal entry live if it must remain after closing the app?

**Solution:** In persistent storage such as a database or file, accessed through an appropriate data layer. An Activity field is not sufficient.

### Exercise 3: Find the lifecycle bug

A singleton stores a reference to `MainActivity` forever. What can go wrong?

**Solution:** The Activity may be destroyed but kept in memory by the singleton, causing a memory leak and stale screen reference. Avoid storing Activity references in long-lived objects.

### Exercise 4: Handle a recreated screen

What approach helps a screen display the same selected task after recreation?

**Solution:** Keep the selected task identifier in saved UI state or a ViewModel as appropriate, then reload durable task data from the repository.

## Coding challenge: Trace a lifecycle

### Task

Given this event order, identify which callbacks occur and what should be saved: launch the app, open a temporary permission dialog, return to the app, then press Home.

### Solved answer

A simplified trace is:

```text
Launch: onCreate -> onStart -> onResume
Dialog takes focus: onPause
Return from dialog: onResume
Press Home: onPause -> onStop
```

Exact callbacks can vary with the platform window and transition. Save important editable state before leaving the screen using appropriate state and persistence APIs. Do not wait until `onDestroy`, because process termination may not provide a reliable final callback.

## Chapter recap

- Activities move through lifecycle states managed by Android.
- Initialize UI in `onCreate` and keep lifecycle callbacks short.
- Visible and foreground are different states.
- Store each kind of data at a scope appropriate to its lifetime.
- Avoid retaining Activity references beyond the Activity's lifecycle.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
