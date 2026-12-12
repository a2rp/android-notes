# Chapter 054 - Choose Between Compose and the View System

## Two Android UI approaches

Android projects may build interfaces with Jetpack Compose, the declarative Kotlin UI toolkit, or the traditional View system, often using XML layout resources. Both approaches are used in real apps.

- Compose describes UI from state using composable functions.
- The View system creates and arranges View objects, often from XML layouts.

Choose based on project context, team experience, existing code, library support, and migration goals. New work commonly uses Compose, while maintaining older apps often requires reading and changing View-based screens.

## Declarative and imperative thinking

In Compose, describe the UI for current state:

```kotlin
Text(if (isComplete) "Complete" else "In progress")
```

With Views, code may find a TextView and set its text when state changes:

```kotlin
statusTextView.text = if (isComplete) "Complete" else "In progress"
```

Compose emphasizes describing the desired result. View code often mutates existing UI objects. Both still require clear state management.

## XML layouts and View objects

XML files can define a view hierarchy and layout parameters. Kotlin code inflates or binds the layout and responds to UI events. ViewBinding generates type-safe references to views and is safer than repeated manual lookups.

A View-based screen can contain buttons, text fields, lists, and nested layouts. Understand lifecycle ownership and avoid holding Views beyond their screen lifetime.

## Interoperability

Compose and Views can be used together during gradual migration:

- `ComposeView` can host Compose content inside a View-based Activity or Fragment.
- `AndroidView` can host an existing custom View inside Compose when a Compose replacement is not practical.

Interop has lifecycle, measurement, and state considerations. Use it intentionally and keep the boundary small.

## Migration strategy

A practical migration can start with one isolated screen or component. Define its inputs and events, then replace only that area. Do not rewrite a stable app solely to use one UI toolkit. Test navigation, focus, accessibility, and state restoration across the interop boundary.

## Questions with solved answers

### 1. Is the View system obsolete?

No. Many existing Android apps and libraries use Views, and maintaining them requires understanding the system.

### 2. What is the core difference in UI description?

Compose describes the UI for state. View code often changes existing UI objects in response to state updates.

### 3. Can Compose and Views coexist?

Yes. Interop tools allow one system to host content from the other, which can support incremental migration.

### 4. Should a stable app be rewritten just to switch toolkits?

No. Migrate when there is a clear product or maintenance benefit and do so incrementally.

### 5. What is ViewBinding useful for?

It provides generated, type-safe references to views in XML layouts, reducing manual lookup errors.

## Exercises with solutions

### Exercise 1: Choose a strategy

A project has many stable XML screens and one new isolated feature. What is a reasonable approach?

**Solution:** Build the new feature in Compose if it fits team and project needs, and use an interop boundary while leaving stable screens intact.

### Exercise 2: Identify declarative code

Which line describes UI based on state?

```kotlin
Text(if (complete) "Done" else "Open")
```

**Solution:** This Compose line is declarative because it describes the text for the current state.

### Exercise 3: Avoid a View leak

A singleton stores a TextView after its Fragment view is destroyed. What is the problem?

**Solution:** It retains a short-lived View and possibly its screen context, causing stale references and memory leaks. Clear View references when the view lifecycle ends.

### Exercise 4: Plan a migration

What should be tested after replacing one XML component with Compose?

**Solution:** Test sizing, focus, accessibility, lifecycle, state restoration, interaction, and behavior across the host boundary.

## Coding challenge: Plan a mixed screen

### Task

A legacy screen has an XML toolbar and a complex custom map View. You want to replace only the settings panel with Compose. Describe a safe incremental design.

### Solved answer

Keep the Activity or Fragment and map View in place. Embed a `ComposeView` in the settings panel area, provide the Compose content with explicit state and callbacks, and bind its lifecycle to the host view lifecycle. Test resizing, cleanup when the host view is destroyed, accessibility traversal, and interactions with the toolbar. Replace the map only later if a clear benefit exists.

## Chapter recap

- Compose and Views are both relevant in Android projects.
- Compose is declarative; View code often updates existing UI objects.
- Interop enables gradual changes.
- Migrate one bounded feature at a time and test lifecycle and accessibility.
- Choose a UI approach based on project needs rather than fashion alone.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
