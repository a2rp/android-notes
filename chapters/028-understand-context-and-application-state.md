# Chapter 028 - Understand Context and Application State

## What is a Context?

A Context is an Android handle that lets code interact with app or system resources. It can be used to access resources, start certain components, obtain system services, and create UI-related objects. Context is not a screen and should not be treated as a generic global object.

Common context types include:

- **Activity context**: tied to a particular Activity and its UI theme and lifecycle.
- **Application context**: tied to the app process rather than one screen.

Use the context that matches the operation and lifetime.

## Activity context

An Activity is a Context. It is often the correct context when creating UI-related objects or launching an Activity from the current screen.

```kotlin
val intent = Intent(this, DetailsActivity::class.java)
startActivity(intent)
```

Inside an Activity, `this` refers to that Activity. When using a different class, pass an Activity context explicitly only when the operation needs it.

## Application context

The application context can be useful for app-wide operations that should not depend on one Activity, such as obtaining certain system services or initializing a process-wide library.

Do not use application context for UI that needs an Activity theme or window. Do not assume that replacing every Activity context with application context is safer. Match the context to the task.

## Avoid memory leaks

A memory leak can happen when an object keeps a reference to something that should have been released. A long-lived singleton storing an Activity context can keep the whole screen alive after it is destroyed.

Risky design:

```kotlin
object GlobalStore {
    var activity: Activity? = null
}
```

Better design: pass a short-lived Activity context only to the operation that needs it, use application context only for appropriate app-wide work, and avoid storing UI contexts in long-lived objects.

## App state has different lifetimes

Choose storage based on how long information should live:

| State | Example | Possible owner |
|---|---|---|
| Temporary composable state | Whether a small menu is expanded | Compose state |
| Screen state | Current search results | ViewModel or state holder |
| Restorable UI state | Selected tab after recreation | Saved state mechanism |
| Durable app data | User's saved tasks | Database or file through a repository |
| Process-wide configuration | An initialized app service | Application-level owner when appropriate |

Avoid putting all state in a singleton. Clear ownership makes testing and lifecycle behavior easier to understand.

## `Context` is not the same as a ViewModel

A ViewModel can survive certain UI recreation events and hold screen-related state, but it should not keep an Activity reference. Use lifecycle-aware abstractions and pass application-level dependencies through appropriate constructors when required.

## Questions with solved answers

### 1. What does a Context provide?

It provides access to app and system resources and operations, with a scope tied to an Activity or the application.

### 2. Why can storing an Activity in a singleton cause a leak?

The singleton may outlive the Activity and keep its object graph in memory after the UI should be released.

### 3. Should application context be used for every operation?

No. UI and theme-related operations often need an Activity context. Choose the context appropriate to the task.

### 4. Where should saved user tasks live?

In persistent storage accessed through a repository, not only in a Context or Activity field.

### 5. Should a ViewModel retain an Activity reference?

No. A ViewModel can outlive an Activity instance during recreation, so retaining it can leak the old screen.

## Exercises with solutions

### Exercise 1: Choose a context

You need to start an Activity from the current Activity. Which context is suitable?

**Solution:** The current Activity context, because it is the screen launching the destination.

### Exercise 2: Diagnose the leak

A process-wide object stores the current Activity. Why is that unsafe?

**Solution:** The process-wide object can remain after the Activity is destroyed and keep the old Activity and its views in memory.

### Exercise 3: Choose a state owner

Where should a temporary dropdown expanded flag live?

**Solution:** In local UI state if it only affects the current screen and does not need durable persistence.

### Exercise 4: Choose durable storage

Where should a note remain after the app process is killed and restarted?

**Solution:** In a persistent data store such as a database or file, accessed through the app's data layer.

## Coding challenge: Review context ownership

### Task

Refactor the following design in words: a singleton stores an Activity and uses it later to show a toast. Explain a safer approach.

### Solved answer

Do not store the Activity in the singleton. Trigger the user message from a lifecycle-aware UI owner while that screen is active, or expose an event/state that the UI observes. If a background operation only needs app-level resources, pass application context to the operation rather than retaining an Activity. The UI should not be shown after its owner is gone.

Illustrative event model:

```kotlin
sealed interface UiMessage {
    data class ShowText(val value: String) : UiMessage
}
```

The ViewModel can emit a message event, and the Activity or composable consumes it while active. This avoids a process-wide object holding a destroyed screen.

## Chapter recap

- Context provides access to app and system operations.
- Activity and application contexts have different lifetimes and UI behavior.
- Never keep an Activity context in a long-lived singleton or ViewModel.
- Give each piece of state an owner and lifetime that fit its use.
- Persist important user data outside transient UI objects.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
