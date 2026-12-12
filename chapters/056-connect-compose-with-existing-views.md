# Chapter 056 - Connect Compose with Existing Views

## Why interoperability matters

Many apps contain both Compose UI and the traditional View system. Interoperability APIs let teams migrate gradually, reuse a specialized existing View, or add Compose to a legacy screen without rewriting the whole app.

There are two common directions:

- Host Compose inside a View-based screen with `ComposeView`.
- Host a View inside Compose with `AndroidView`.

## Host Compose in a View-based layout

A layout can contain a `ComposeView`:

```xml
<androidx.compose.ui.platform.ComposeView
    android:id="@+id/composePanel"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

A Fragment can set content in the view lifecycle:

```kotlin
binding.composePanel.setViewCompositionStrategy(
    ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
)
binding.composePanel.setContent {
    StudyAppTheme {
        SettingsPanel(state = state, onSave = onSave)
    }
}
```

Choose a disposal strategy that matches the host lifecycle so the composition does not outlive its View. In a Fragment, lifecycle ownership changes as its view is created and destroyed.

## Host an existing View in Compose

`AndroidView` can create and update a View:

```kotlin
@Composable
fun LegacyChart(data: ChartData) {
    AndroidView(
        factory = { context -> LegacyChartView(context) },
        update = { view -> view.render(data) }
    )
}
```

`factory` creates the View. `update` applies current Compose state to it. Avoid performing expensive work in `update` because it can run as inputs change.

## State and lifecycle boundaries

Use a clear source of truth. Compose state should be passed into the View or ComposeView, and events from the View should be reported back through callbacks. Do not let both systems keep conflicting copies of the same value.

Check lifecycle behavior for listeners, animations, and resources owned by the View. Remove listeners and release resources when the host is disposed.

## Accessibility and measurement

Interop can change focus order, semantics, sizing, and scrolling. Test the actual mixed screen with screen readers and different window sizes. Views may measure differently from Compose layouts, so verify the result at runtime.

## Questions with solved answers

### 1. What does `ComposeView` do?

It hosts Compose content within a View-based hierarchy.

### 2. What does `AndroidView` do?

It hosts an Android View inside a Compose UI.

### 3. What is `factory` used for in `AndroidView`?

It creates the View instance.

### 4. What is `update` used for?

It applies current inputs or state to the existing View when relevant values change.

### 5. Why choose a composition disposal strategy?

It ties the Compose composition lifetime to the host lifecycle and helps prevent stale work or leaked views.

## Exercises with solutions

### Exercise 1: Reuse a custom chart

An app has a custom View chart that would be expensive to rewrite. How can Compose display it?

**Solution:** Host it with `AndroidView`, create it in `factory`, and pass updated chart data in `update`.

### Exercise 2: Add Compose to one legacy section

A Fragment has a View-based toolbar and a settings panel. How can only the panel migrate?

**Solution:** Place a `ComposeView` in the existing layout and set its content from the Fragment view lifecycle with an appropriate disposal strategy.

### Exercise 3: Avoid duplicate state

Both a View and Compose maintain their own selected tab value. What can go wrong?

**Solution:** The two values can disagree. Choose one source of truth and synchronize the other system through explicit inputs and callbacks.

### Exercise 4: Test an interop boundary

What should be tested besides visual appearance?

**Solution:** Lifecycle cleanup, focus order, screen-reader semantics, state changes, sizing, scrolling, and behavior after the host is recreated.

## Coding challenge: Embed a legacy color picker

### Task

Write a composable that hosts a `LegacyColorPickerView`, passes the selected color into it, and reports a changed color back to a callback.

### Solved answer

```kotlin
@Composable
fun LegacyColorPicker(
    selectedColor: Int,
    onColorSelected: (Int) -> Unit
) {
    AndroidView(
        factory = { context ->
            LegacyColorPickerView(context).apply {
                setOnColorChangedListener { color -> onColorSelected(color) }
            }
        },
        update = { view ->
            view.setSelectedColor(selectedColor)
        }
    )
}
```

The composable passes the current selected color down and reports changes up. A real View should avoid firing a redundant change callback when `update` merely applies the current state.

## Chapter recap

- ComposeView places Compose inside a View hierarchy.
- AndroidView places a View inside Compose.
- Tie composition and View lifetimes to the correct owner.
- Pass state down and events up across the boundary.
- Test accessibility, sizing, focus, and cleanup in mixed screens.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
