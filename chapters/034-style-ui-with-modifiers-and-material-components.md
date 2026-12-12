# Chapter 034 - Style UI with Modifiers and Material Components

## Modifiers describe appearance and behavior

A Modifier can change a composable's size, position, padding, background, click behavior, semantics, and more. Modifiers are commonly passed through a composable parameter so callers can control placement.

```kotlin
@Composable
fun LessonTitle(title: String, modifier: Modifier = Modifier) {
    Text(text = title, modifier = modifier)
}
```

The default lets the component work without a modifier, while a parent can add one:

```kotlin
LessonTitle("Compose", Modifier.padding(16.dp))
```

## Modifier order is meaningful

```kotlin
Modifier
    .clip(RoundedCornerShape(12.dp))
    .background(MaterialTheme.colorScheme.surfaceVariant)
    .padding(16.dp)
```

This sequence clips and colors the area, then adds inner spacing. Reordering modifiers can change the size or visible shape. Build the layout incrementally and preview the result.

## Use density-independent units

- **dp** is for layout dimensions and spacing.
- **sp** is for text size and respects user font scaling.

Example:

```kotlin
Text(
    text = "Study today",
    fontSize = 20.sp,
    modifier = Modifier.padding(16.dp)
)
```

Do not use raw pixel values for ordinary app layout because screen densities vary. Do not disable font scaling just to force text into a small fixed box.

## Use Material components and theme values

Material components provide familiar interaction patterns and accessibility behavior. A theme provides shared colors, typography, and shapes:

```kotlin
@Composable
fun PrimaryAction(onClick: () -> Unit) {
    Button(onClick = onClick) {
        Text("Continue")
    }
}
```

Use theme colors rather than scattering hard-coded colors across every screen:

```kotlin
Text(
    text = "Your progress",
    color = MaterialTheme.colorScheme.primary,
    style = MaterialTheme.typography.titleLarge
)
```

A theme makes global visual adjustments easier and supports light and dark schemes.

## Clickable surfaces and semantics

Prefer components with built-in semantics, such as `Button`, for actions. If a custom clickable surface is needed, provide appropriate role and interaction feedback. Do not make a plain Text look like a button without conveying its action to assistive technologies.

## Content padding and touch targets

Visual spacing and touch target size are different concerns. A small icon may need a larger clickable area. Prefer established Material controls and check that controls can be reached and activated comfortably.

## Avoid style duplication

If multiple screens use the same card shape, spacing, or type style, centralize shared values in a theme or reusable component. Avoid creating a design system before you have repeated patterns, but do not let every screen invent unrelated colors and dimensions.

## Questions with solved answers

### 1. What can a Modifier change?

It can affect layout, drawing, input, and semantics of a composable.

### 2. Why does modifier order matter?

Each modifier wraps or transforms the prior result, so sequence changes the final layout or drawing.

### 3. Which unit should be used for text size?

Use `sp`, which supports user font scaling.

### 4. Which unit is common for padding and element size?

Use `dp` for density-independent layout dimensions.

### 5. Why use theme colors?

They keep the interface consistent and make theme changes easier.

## Exercises with solutions

### Exercise 1: Add padding

Give a text element 12 dp of space around it.

**Solution:**

```kotlin
Text("Progress", modifier = Modifier.padding(12.dp))
```

### Exercise 2: Style a title

Use the theme's large title style and primary color.

**Solution:**

```kotlin
Text(
    text = "Study Plan",
    style = MaterialTheme.typography.titleLarge,
    color = MaterialTheme.colorScheme.primary
)
```

### Exercise 3: Pick a unit

Choose a unit for a 24-unit icon size and a 18-unit font size.

**Solution:** Use `24.dp` for icon dimensions and `18.sp` for text size.

### Exercise 4: Improve an action

A clickable Text says `Delete` but does not expose button semantics. What should you use?

**Solution:** Use a Material `Button` or another suitable interactive component, with an accessible label and clear destructive-action confirmation if needed.

## Coding challenge: Create a themed lesson card

### Task

Create a reusable composable that accepts a title and subtitle, uses theme surface colors and typography, applies rounded corners and spacing, and accepts a parent modifier.

### Solved answer

```kotlin
@Composable
fun LessonCard(
    title: String,
    subtitle: String,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .clip(RoundedCornerShape(16.dp))
            .background(MaterialTheme.colorScheme.surfaceVariant)
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(6.dp)
    ) {
        Text(title, style = MaterialTheme.typography.titleMedium)
        Text(
            subtitle,
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}
```

The caller can control outer placement through `modifier`; the component owns its internal shape, color, and spacing. Check the resulting contrast in light and dark themes.

## Chapter recap

- Modifiers control layout, visual styling, interaction, and semantics.
- Modifier order affects the result.
- Use dp for layout and sp for text.
- Theme values and Material components help provide consistency and accessibility.
- Reusable components should accept a modifier and expose clear inputs.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
