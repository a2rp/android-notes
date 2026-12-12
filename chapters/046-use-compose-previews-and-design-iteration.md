# Chapter 046 - Use Compose Previews and Design Iteration

## What a preview does

A Compose preview lets you inspect a composable in the development environment without installing the full app for every small visual change. It is useful for trying sample values, themes, and layout conditions quickly.

A preview does not replace running the app. It may not reproduce device behavior, permissions, network loading, system bars, or every runtime interaction.

## Create a preview

```kotlin
@Preview(showBackground = true)
@Composable
private fun LessonCardPreview() {
    StudyAppTheme {
        LessonCard(
            title = "Compose layouts",
            subtitle = "Practice Column, Row, and Box"
        )
    }
}
```

A preview function should be small and provide representative sample input. It can wrap the component in the same theme used by the app.

## Preview multiple states

Create previews for different important states:

- short and long text;
- empty and populated content;
- success and error states;
- light and dark appearance;
- narrow and wide layout conditions;
- larger font scale when supported by the preview tools.

This helps reveal clipping, contrast problems, and layout assumptions early.

## Keep previews independent of live data

Avoid requiring a live network request, database connection, or sign-in to render a preview. Pass sample models into a stateless composable. Keep data loading in a state holder and provide preview-specific sample values.

```kotlin
@Preview(showBackground = true)
@Composable
private fun EmptyTasksPreview() {
    StudyAppTheme {
        TaskListContent(tasks = emptyList(), isLoading = false)
    }
}
```

## Iterate in small steps

A useful visual iteration loop is:

1. Build a focused composable.
2. Preview with typical values.
3. Preview edge cases such as long text or empty lists.
4. Adjust spacing, style, semantics, or layout.
5. Run the app on an emulator or device.
6. Test real interaction and accessibility behavior.

Do not optimize visual details before checking whether the information hierarchy and user task are clear.

## Questions with solved answers

### 1. Does a preview prove runtime behavior works?

No. It provides a quick visual rendering but does not replace running and testing the app.

### 2. Why use sample data in a preview?

It keeps the preview fast and independent of network, database, and login state.

### 3. Which text cases are useful to preview?

Typical, very short, and long values, along with translated text when available.

### 4. Why preview empty and error states?

They reveal layout and messaging problems that a populated success state may hide.

### 5. Should every small composable have a preview?

Not necessarily. Preview useful independent UI pieces and states where visual inspection helps.

## Exercises with solutions

### Exercise 1: Add a preview

What two annotations are commonly needed for a Compose preview function?

**Solution:** `@Preview` and `@Composable`.

### Exercise 2: Isolate data loading

A composable preview starts a database query and fails without a database. What should be changed?

**Solution:** Separate the presentational composable from data loading and pass sample state to the preview.

### Exercise 3: Find a text overflow risk

A card title can be up to 100 characters. Which preview case should you add?

**Solution:** A preview with a long title, and inspect wrapping, truncation, and card height.

### Exercise 4: Verify a preview finding

A preview looks correct but a button doesn't work on a device. What should you test next?

**Solution:** Run the app and test actual interaction, state updates, and callback behavior on an emulator or device.

## Coding challenge: Preview a loading, empty, and populated screen

### Task

Create a small state model for a lesson list and define three preview cases that render loading, empty, and populated content.

### Solved answer

```kotlin
sealed interface LessonListState {
    data object Loading : LessonListState
    data object Empty : LessonListState
    data class Ready(val titles: List<String>) : LessonListState
}

@Composable
fun LessonListContent(state: LessonListState) {
    when (state) {
        LessonListState.Loading -> CircularProgressIndicator()
        LessonListState.Empty -> Text("No lessons yet")
        is LessonListState.Ready -> LazyColumn {
            items(state.titles) { title -> Text(title) }
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun EmptyLessonsPreview() {
    StudyAppTheme { LessonListContent(LessonListState.Empty) }
}
```

Create similar preview functions for `Loading` and `Ready(listOf("Kotlin", "Compose"))`. These previews validate the presentation of different states without requiring live data.

## Chapter recap

- Previews speed up visual checks for independent composables.
- Use representative sample data and state variants.
- Previews do not replace runtime, interaction, or accessibility testing.
- Keep data access separate from presentational UI.
- Iterate in small steps and verify on real targets.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
