# Chapter 042 - Create Themes, Colors, and Typography

## Why themes help

A theme centralizes visual decisions so screens share colors, typography, and shapes. Changing a theme can update the app consistently instead of editing every composable separately.

Material Compose exposes theme values through `MaterialTheme`, such as `colorScheme`, `typography`, and `shapes`.

```kotlin
Text(
    text = "Today's progress",
    color = MaterialTheme.colorScheme.primary,
    style = MaterialTheme.typography.titleLarge
)
```

Use semantic roles like `primary`, `surface`, and `error` rather than thinking only in raw color names. Semantic roles explain how a color is used.

## Define a color scheme

A color scheme contains paired roles for foreground and background colors. For example, content placed on a primary background should use the matching `onPrimary` color so contrast remains intentional.

```kotlin
Surface(color = MaterialTheme.colorScheme.primary) {
    Text(
        text = "Start learning",
        color = MaterialTheme.colorScheme.onPrimary
    )
}
```

Do not assume that black text is readable on every background. Check contrast in light and dark modes and for disabled or error states.

## Typography

Typography roles establish a hierarchy for large headings, titles, body text, and labels. Use the role that matches the content rather than assigning unrelated sizes on every screen.

```kotlin
Text("Course title", style = MaterialTheme.typography.headlineSmall)
Text("Short description", style = MaterialTheme.typography.bodyMedium)
```

Text size uses `sp`, which respects the user's font scaling preference. Allow layouts to expand when text grows instead of clipping long content.

## Light and dark appearance

A theme can choose a light or dark color scheme based on the user's preference or app setting. Use theme roles throughout the app so components adapt together. Avoid hard-coded backgrounds that remain bright in dark mode unless that is a deliberate design choice.

```kotlin
@Composable
fun StudyAppTheme(content: @Composable () -> Unit) {
    val darkMode = isSystemInDarkTheme()
    val colors = if (darkMode) darkColorScheme() else lightColorScheme()
    MaterialTheme(colorScheme = colors, content = content)
}
```

The example uses default schemes for illustration. A real app may define brand colors and verify contrast for every role.

## Shapes and spacing

A theme can establish common shapes. Spacing can also follow a small consistent scale, such as 4, 8, 12, 16, and 24 dp. Consistent values help screens feel related and make layout adjustments easier.

Do not create dozens of nearly identical values. Begin with the repeated visual patterns in the app.

## Dynamic color and user preference

Some devices can provide dynamic color palettes. Supporting dynamic colors can help an app fit the system appearance, but test that important text and actions remain distinguishable. Provide a brand or default fallback for devices that do not offer the feature.

Respect the user's system font size and contrast settings. Theme adaptation should preserve readability and meaning.

## Questions with solved answers

### 1. Why use semantic color roles?

They describe color purpose, such as primary action or error, and make theme adaptation clearer.

### 2. What is the purpose of `onPrimary`?

It is a foreground color intended for content placed on the primary color role.

### 3. Why use typography roles?

They provide a consistent visual hierarchy and reduce arbitrary per-screen text styles.

### 4. Should text scale be disabled to fit a layout?

No. Layout should adapt to user font scaling so content remains accessible.

### 5. Is one dark palette automatically accessible?

No. Contrast and readability still need to be checked for each combination and state.

## Exercises with solutions

### Exercise 1: Select a text role

Choose a style for a page heading and a paragraph.

**Solution:** Use a heading role such as `headlineSmall` or `titleLarge` for the page heading and `bodyMedium` for the paragraph.

### Exercise 2: Select text on a primary button

Which theme roles can describe the button background and its content?

**Solution:** Use `primary` for the container and `onPrimary` for the label, or use a Material Button that applies the correct theme roles.

### Exercise 3: Dark mode bug

A screen uses a hard-coded white background and hard-coded dark text. What may happen in dark mode?

**Solution:** The screen may remain too bright or clash with the rest of the interface. Use theme surface and content roles so it adapts.

### Exercise 4: Large font support

A heading is clipped when the user increases system font size. What should be changed?

**Solution:** Avoid fixed-height clipping, allow wrapping or scrolling, and use scalable `sp` typography.

## Coding challenge: Build a themed status card

### Task

Create a composable that shows a title and status message using theme colors and typography. Use an error color when there is an error and a normal surface otherwise.

### Solved answer

```kotlin
@Composable
fun StatusCard(title: String, message: String, isError: Boolean) {
    val background = if (isError) {
        MaterialTheme.colorScheme.errorContainer
    } else {
        MaterialTheme.colorScheme.surfaceVariant
    }
    val foreground = if (isError) {
        MaterialTheme.colorScheme.onErrorContainer
    } else {
        MaterialTheme.colorScheme.onSurfaceVariant
    }

    Column(
        modifier = Modifier
            .fillMaxWidth()
            .background(background, RoundedCornerShape(12.dp))
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(6.dp)
    ) {
        Text(title, color = foreground, style = MaterialTheme.typography.titleMedium)
        Text(message, color = foreground, style = MaterialTheme.typography.bodyMedium)
    }
}
```

The component uses paired semantic roles for error and normal states. Verify that the chosen scheme provides sufficient contrast in both light and dark appearances.

## Chapter recap

- Themes centralize colors, typography, and shapes.
- Semantic color roles communicate purpose and help adapt appearances.
- Typography roles create hierarchy while respecting font scaling.
- Test light, dark, dynamic, and high-text-scale situations.
- Consistency should improve clarity, not override readability.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
