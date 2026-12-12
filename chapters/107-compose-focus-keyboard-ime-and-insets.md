# Chapter 107 - Handle Compose Focus, Keyboard, IME, and Insets

Android interfaces must adapt when a keyboard opens, system bars overlap content, or a user navigates without touch. Compose provides focus APIs, keyboard actions, and window inset support to help screens remain usable.

## Request and observe focus

`FocusRequester` can move focus to a field after a user action or screen event.

```kotlin
val focusRequester = remember { FocusRequester() }
OutlinedTextField(
    value = email,
    onValueChange = onEmailChange,
    modifier = Modifier.focusRequester(focusRequester),
    label = { Text("Email") }
)
Button(onClick = { focusRequester.requestFocus() }) {
    Text("Enter email")
}
```

Do not request focus unconditionally on every recomposition. Trigger focus from a deliberate event or a keyed effect.

## Keyboard actions

```kotlin
OutlinedTextField(
    value = email,
    onValueChange = onEmailChange,
    keyboardOptions = KeyboardOptions(
        keyboardType = KeyboardType.Email,
        imeAction = ImeAction.Next
    ),
    keyboardActions = KeyboardActions(
        onNext = { passwordFocusRequester.requestFocus() }
    )
)
```

Choose an input type that matches the field and provide a sensible IME action. The keyboard action should move focus or submit only when the form is valid.

## Keep focused content visible

A keyboard can cover the focused field or submit button. Use scrolling containers and insets-aware layouts. `BringIntoViewRequester` can request that a focused item be scrolled into view when needed.

## Window insets and edge-to-edge layout

System bars, display cutouts, and the on-screen keyboard occupy window insets. Use Compose inset modifiers such as safe drawing or IME padding to prevent important content from being obscured. Avoid applying the same inset padding twice when a parent already handles it.

```kotlin
Scaffold(
    modifier = Modifier.fillMaxSize(),
    contentWindowInsets = WindowInsets.safeDrawing
) { padding ->
    Column(
        Modifier
            .padding(padding)
            .imePadding()
    ) {
        // Screen content
    }
}
```

Validate the exact inset behavior for the app's edge-to-edge configuration. System bar handling depends on window setup and target platform behavior.

## Keyboard and D-pad navigation

For tablets, TVs, keyboards, or switch access, establish a logical focus order. Focusable controls need clear focus indication. Do not make important actions available only through touch gestures.

## Questions with answers

1. **Should `requestFocus()` run on every recomposition?** No. Request it in response to a meaningful event or effect.
2. **What does `ImeAction.Next` communicate?** The keyboard should provide a next-field action.
3. **Why use insets-aware padding?** It keeps content clear of system bars and the keyboard.
4. **What can `BringIntoViewRequester` help with?** Scrolling a focused or important child into visible bounds.
5. **Why test with a hardware keyboard?** It reveals missing focus behavior and inaccessible touch-only flows.

## Solved exercises

1. **An email field should show an email keyboard.** Set `KeyboardType.Email` and an appropriate IME action.
2. **The submit button is hidden by the keyboard.** Make the content scrollable and handle IME insets, then test on a small screen.
3. **Focus jumps to the first field each time the screen redraws.** Move the focus request out of the composable body and tie it to a one-time event or effect.
4. **A desktop-style keyboard user cannot reach a custom control.** Make it focusable, add a logical traversal order, and expose a visible focus state.

## Solved coding challenge: email and password focus flow

```kotlin
@Composable
fun SignInFields(email: String, onEmail: (String) -> Unit,
                 password: String, onPassword: (String) -> Unit,
                 onSubmit: () -> Unit) {
    val passwordFocus = remember { FocusRequester() }
    Column(Modifier.verticalScroll(rememberScrollState()).imePadding()) {
        OutlinedTextField(
            value = email,
            onValueChange = onEmail,
            label = { Text("Email") },
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Email,
                imeAction = ImeAction.Next
            ),
            keyboardActions = KeyboardActions(onNext = { passwordFocus.requestFocus() })
        )
        OutlinedTextField(
            value = password,
            onValueChange = onPassword,
            modifier = Modifier.focusRequester(passwordFocus),
            label = { Text("Password") },
            visualTransformation = PasswordVisualTransformation(),
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Password,
                imeAction = ImeAction.Done
            ),
            keyboardActions = KeyboardActions(onDone = { onSubmit() })
        )
    }
}
```

The Next action moves focus to password and Done submits. Production validation should prevent submission when required fields are invalid and expose errors accessibly.

## Chapter recap

Focus, IME actions, and window insets are part of responsive UI. Request focus deliberately, keep fields visible when the keyboard opens, and test navigation with touch, keyboard, and accessibility tools.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
