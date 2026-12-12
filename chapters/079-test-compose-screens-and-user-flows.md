# Chapter 079 - Test Compose Screens and User Flows

Compose UI tests interact with semantics rather than relying only on screen coordinates. Semantics describe accessible meaning such as a button label, role, text, and state. This makes tests more robust and supports accessibility too.

## Find and assert UI elements

```kotlin
@get:Rule
val composeRule = createComposeRule()

@Test
fun greetingIsShown() {
    composeRule.setContent { Text("Welcome back") }
    composeRule.onNodeWithText("Welcome back").assertIsDisplayed()
}
```

Use clear text and semantics. If multiple elements share a label, scope the query or add a test tag to the meaningful container.

## Interact with controls

```kotlin
@Test
fun buttonUpdatesCounter() {
    composeRule.setContent { CounterScreen() }
    composeRule.onNodeWithText("Add one").performClick()
    composeRule.onNodeWithText("Count: 1").assertIsDisplayed()
}
```

A flow test should verify what a person can observe: enter data, tap a control, and confirm the resulting state. Do not test private composable implementation details.

## Use semantics and tags

```kotlin
Button(
    onClick = onSave,
    modifier = Modifier.testTag("save-button")
) {
    Text("Save")
}
```

Then query by tag when text is localized or not unique:

```kotlin
composeRule.onNodeWithTag("save-button").assertIsEnabled()
```

Prefer meaningful visible labels when possible. A test tag should supplement semantics, not replace an accessible label.

## Test state and accessibility

Test loading, empty, success, and error states. Check that controls have useful labels and that important actions are enabled or disabled correctly. A screen may look right but still expose poor semantics to screen readers.

For asynchronous UI, Compose testing synchronizes with many UI operations automatically. If the app uses external background work, provide controllable fakes or explicit idling resources rather than arbitrary sleeps.

## Questions with answers

1. **What do Compose tests query?** The semantics tree, which describes user-facing meaning and interaction.
2. **Why are coordinate-only tests fragile?** Small layout changes can shift positions without changing the feature behavior.
3. **When is a test tag useful?** When visible text is ambiguous or unsuitable as a stable selector.
4. **Should a tag replace a button's accessible label?** No. Keep meaningful semantics for assistive technology.
5. **What states should a data screen test?** Loading, empty, success, and error states as relevant.

## Solved exercises

1. **Find a button labeled `Continue` and tap it.** `onNodeWithText("Continue").performClick()`.
2. **Assert a progress indicator is visible.** Query its semantics or a stable tag and call `assertIsDisplayed()`.
3. **A button has no text but is a save icon.** Add a content description such as `Save` and test that semantic label.
4. **A test uses a 3-second sleep for loading.** Replace with controlled fake work or Compose synchronization.

## Solved coding challenge: test adding a task

```kotlin
@Test
fun addTaskShowsItInList() {
    composeRule.setContent { TaskScreen(initialTasks = emptyList()) }

    composeRule.onNodeWithTag("task-input").performTextInput("Read Android notes")
    composeRule.onNodeWithText("Add task").performClick()

    composeRule.onNodeWithText("Read Android notes").assertIsDisplayed()
}
```

The screen must assign `task-input` to its text field and expose the add action with visible text. A stronger test also verifies that blank input is rejected and that the field has a useful label.

## Chapter recap

Test Compose through semantics: query, interact, and assert what users can perceive. Cover meaningful states, use tags carefully, and prefer controlled asynchronous work over timing sleeps.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
