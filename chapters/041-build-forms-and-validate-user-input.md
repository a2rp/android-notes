# Chapter 041 - Build Forms and Validate User Input

## Forms collect structured input

A form asks a user for information such as a name, search phrase, email address, or task title. A good form explains what is required, uses the right input type, validates clearly, and does not discard the user's text when an error occurs.

## Controlled text fields

```kotlin
@Composable
fun TaskTitleField(value: String, onValueChange: (String) -> Unit) {
    OutlinedTextField(
        value = value,
        onValueChange = onValueChange,
        label = { Text("Task title") },
        singleLine = true
    )
}
```

The state owner holds `value`. The TextField reports changes through `onValueChange`. This keeps the displayed text synchronized with the current state.

## Validate input at the right time

Some validation can happen as the user types, such as character limits. Other checks are less distracting after the user submits. Avoid showing an error before the user has had a chance to enter anything unless the requirement is immediately important.

A simple validation function:

```kotlin
fun validateTaskTitle(input: String): String? {
    val title = input.trim()
    return when {
        title.isEmpty() -> "Enter a task title"
        title.length > 80 -> "Use 80 characters or fewer"
        else -> null
    }
}
```

A null result means the title passed this check. The function can be unit tested without an Android UI.

## Show errors accessibly

```kotlin
OutlinedTextField(
    value = title,
    onValueChange = onTitleChange,
    label = { Text("Task title") },
    isError = titleError != null,
    supportingText = {
        titleError?.let { Text(it) }
    }
)
```

Do not communicate errors only with color. Use clear text and appropriate semantics. Keep the user's entered value visible so they can correct it.

## Use appropriate keyboard options

Choose a keyboard type that helps the user enter the expected data, such as email or numeric input. Keyboard configuration improves convenience but does not validate the value. Always validate the actual input.

## Validation layers

- **UI validation** helps the user correct obvious input quickly.
- **Domain validation** enforces business rules before accepting data.
- **Server validation** protects shared data and must not trust the client.

A malicious or modified client can bypass UI checks. Server-side rules remain necessary for security and data integrity.

## Prevent duplicate form submission

Show progress while saving, disable repeated submission where appropriate, and display a success or recoverable error state. If the operation is retried, consider whether duplicate creation is possible and how the data layer prevents it.

## Questions with solved answers

### 1. What does a TextField's `onValueChange` provide?

It provides the new text so the state owner can update the field's value.

### 2. Is choosing a numeric keyboard enough to ensure valid input?

No. Users or programmatic sources can still provide invalid values. Validate the value itself.

### 3. Should an error be communicated only by red color?

No. Include clear error text and suitable accessibility semantics.

### 4. Can client-side validation replace server validation?

No. Client checks improve user experience, but shared data must be validated by the trusted server or data authority.

### 5. What should happen to a field after validation fails?

Preserve the user's text, show a specific actionable message, and let the user correct it.

## Exercises with solutions

### Exercise 1: Validate a required field

Write a function that returns an error if a title is blank after trimming.

**Solution:**

```kotlin
fun titleError(value: String): String? =
    if (value.trim().isEmpty()) "Title is required" else null
```

### Exercise 2: Validate a positive quantity

Parse a text quantity and reject missing, invalid, zero, or negative values.

**Solution:**

```kotlin
fun parseQuantity(input: String): Int? {
    val quantity = input.toIntOrNull() ?: return null
    return quantity.takeIf { it > 0 }
}
```

### Exercise 3: Choose keyboard and validation

A field accepts an email address. What keyboard is helpful, and what still must be done?

**Solution:** An email-friendly keyboard can help entry. The app must still validate that the value is present and meets the required format or server rules.

### Exercise 4: Handle save failure

A form submission fails because the network is unavailable. What should the UI do?

**Solution:** Preserve entered data, show a clear retryable error, and let the user retry when ready.

## Coding challenge: Build a validated task form

### Task

Create a form state model with a task title and error. On submit, reject blank titles, reject titles longer than 80 characters, and otherwise return a normalized title.

### Solved answer

```kotlin
data class TaskFormResult(val normalizedTitle: String?, val error: String?)

fun submitTaskTitle(input: String): TaskFormResult {
    val title = input.trim()
    return when {
        title.isEmpty() -> TaskFormResult(null, "Enter a task title")
        title.length > 80 -> TaskFormResult(null, "Use 80 characters or fewer")
        else -> TaskFormResult(title, null)
    }
}

fun main() {
    println(submitTaskTitle("   "))
    println(submitTaskTitle("Review Compose"))
}
```

Expected values:

```text
TaskFormResult(normalizedTitle=null, error=Enter a task title)
TaskFormResult(normalizedTitle=Review Compose, error=null)
```

The UI can display the error and keep the raw field value for editing. A real save operation should also apply domain and server validation.

## Chapter recap

- Forms should explain what they need and preserve user input.
- Keep input state in a clear owner and validate with focused functions.
- Use keyboard options for convenience, not as a security check.
- Communicate errors with text, not color alone.
- UI, domain, and server validation have different responsibilities.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
