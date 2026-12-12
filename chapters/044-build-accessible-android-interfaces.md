# Chapter 044 - Build Accessible Android Interfaces

## Accessibility helps more people use an app

An accessible interface supports people who use screen readers, switch access, keyboard navigation, magnification, captions, or larger text. Accessibility also helps in temporary situations, such as using a device in bright light or with one hand.

Accessibility is part of the feature design, not a final decoration step.

## Use semantic controls

Prefer standard components such as Button, Checkbox, RadioButton, and TextField. They communicate purpose and interaction to assistive technologies.

A clickable Text can look like an action but may not expose the same meaning as a button. Use a button for an action and a selectable control for a choice.

## Add useful descriptions

Informative images need a concise description. Decorative images should not create unnecessary screen-reader output.

```kotlin
Image(
    painter = painterResource(R.drawable.course_cover),
    contentDescription = "Cover for the Android basics course"
)
```

For an icon-only action, supply a label such as `Open settings`. If visible text already communicates the icon's meaning, the icon can often be decorative.

## Touch targets and spacing

Interactive elements should be large enough and spaced well enough to activate reliably. Use standard Material controls and check the final hit target rather than only the visible icon size. Avoid placing several small actions so close that a user may activate the wrong one.

## Text scaling and contrast

Support large font settings. Avoid fixed-height text containers that clip content. Check contrast for text and controls in light, dark, disabled, and error states. Do not communicate status by color alone; pair color with text, shape, icon, or another cue.

## Focus and reading order

The screen-reader and keyboard focus order should follow the visual and task order. Group related controls and provide clear labels. Avoid custom focus behavior unless required by a real interaction.

On television, keyboard, and switch navigation, visible focus indicators help users understand which element will activate next.

## Forms and errors

Associate labels with fields, explain required input, and announce validation errors clearly. Preserve user-entered text when validation fails. A required field should not be identified only by color or an unexplained symbol.

## Test accessibility

- Navigate the app using a screen reader.
- Increase system font size and inspect clipping and overlap.
- Use keyboard or switch navigation where relevant.
- Inspect contrast and touch targets.
- Test content descriptions and focus order.
- Ask users with varied access needs to test real tasks when possible.

Automated checks can find some issues, but they cannot fully judge whether language and workflow make sense.

## Questions with solved answers

### 1. Why use a Button instead of clickable Text for an action?

A Button provides expected interaction semantics, focus behavior, and accessibility meaning.

### 2. Should a decorative background image have a spoken description?

Usually no. It adds no useful information and can be skipped by assistive technology.

### 3. Is color alone enough to show an error?

No. Add clear text or another meaningful cue.

### 4. Why test large text settings?

Users may increase font size. A fixed layout can clip or overlap important content.

### 5. Does an automated accessibility check prove the whole app is accessible?

No. It can detect some issues, but task flow and wording still need human testing.

## Exercises with solutions

### Exercise 1: Improve an icon action

An icon-only button opens a menu. What label should it expose?

**Solution:** A concise label such as `Open menu`.

### Exercise 2: Improve an error state

A form field shows a red border but no message. What should be added?

**Solution:** Add a clear error message and ensure it is associated with the field and announced appropriately.

### Exercise 3: Fix clipped text

A screen title is cut off when font size is enlarged. Name two improvements.

**Solution:** Allow text wrapping or flexible height, and avoid fixed dimensions that prevent the layout from expanding.

### Exercise 4: Label decorative imagery

A decorative divider is announced as `blue line image`. What should change?

**Solution:** Mark it decorative with a null content description so it does not interrupt reading.

## Coding challenge: Make an accessible status action

### Task

Create a composable that shows a task title, a completion checkbox, and a labeled action button. Ensure status is communicated with text in addition to the checkbox state.

### Solved answer

```kotlin
@Composable
fun AccessibleTaskRow(
    title: String,
    complete: Boolean,
    onCompleteChange: (Boolean) -> Unit,
    onOpen: () -> Unit
) {
    Row(verticalAlignment = Alignment.CenterVertically) {
        Checkbox(checked = complete, onCheckedChange = onCompleteChange)
        Column(modifier = Modifier.weight(1f)) {
            Text(title)
            Text(if (complete) "Complete" else "Not complete")
        }
        TextButton(onClick = onOpen) {
            Text("Open task")
        }
    }
}
```

The Checkbox exposes selection semantics, a text status provides a non-color cue, and the action has a visible label. Test reading order and large text in the running app.

## Chapter recap

- Use semantic controls and clear labels.
- Describe informative images and skip decorative ones.
- Support touch, focus, screen-reader use, and text scaling.
- Pair color with another cue and provide actionable error text.
- Combine automated checks with real interaction testing.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
