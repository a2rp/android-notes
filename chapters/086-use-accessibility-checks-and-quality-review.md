# Chapter 086 - Use Accessibility Checks and Quality Review

Accessibility helps people with different vision, hearing, movement, and cognitive needs use an app. Build it into design and testing rather than adding it after the interface is complete.

## Semantics and screen readers

Give interactive controls clear labels and roles. Decorative images should not create unnecessary announcements; meaningful images need concise descriptions. Group related information so assistive technology can navigate it in a sensible order.

```kotlin
IconButton(onClick = onSave) {
    Icon(
        imageVector = Icons.Default.Save,
        contentDescription = "Save lesson"
    )
}
```

A visible button label may make a separate icon description redundant. Avoid announcing the same meaning twice.

## Contrast and text scaling

Ensure text and controls remain distinguishable against their backgrounds. Do not communicate status by color alone: pair colors with labels or icons. Use scalable text and test large font settings so content is not clipped.

## Touch and keyboard access

Make controls large enough and well spaced to tap comfortably. Support keyboard or switch navigation where appropriate, and make focus order predictable. Avoid tiny icon-only actions without accessible labels.

## Test with real interaction

- Navigate the app with a screen reader.
- Increase system font and display sizes.
- Check contrast and color-independent status cues.
- Test keyboard focus and switch access where relevant.
- Use accessibility scanners as a supplement, not a replacement for human testing.
- Ask people with disabilities to test important flows when possible.

## Questions with answers

1. **What should a meaningful image have?** A concise content description that communicates its purpose.
2. **Should an image used only for decoration be announced?** Usually no; mark it decorative so it does not add noise.
3. **Why not use color as the only status signal?** People with color-vision differences or certain display settings may not distinguish it.
4. **What happens when users increase font size?** The layout should adapt without clipping key text or actions.
5. **Can an automated scanner prove an app is fully accessible?** No. It finds some issues, but interaction and user testing are also needed.

## Solved exercises

1. **A red field indicates an error but has no text.** Add a clear error message and semantic indication, not color alone.
2. **A save icon has no label.** Add an accessible description such as `Save lesson`.
3. **Large text cuts off a form's submit button.** Allow scrolling or responsive layout and test at larger font sizes.
4. **A screen reader announces a decorative divider.** Remove its accessibility semantics or mark it as decorative.

## Solved coding challenge: accessible validation field

```kotlin
@Composable
fun EmailField(email: String, error: String?, onEmailChange: (String) -> Unit) {
    Column {
        OutlinedTextField(
            value = email,
            onValueChange = onEmailChange,
            label = { Text("Email address") },
            isError = error != null,
            supportingText = {
                if (error != null) Text(error)
            }
        )
        if (error != null) {
            Text(
                text = "Please correct the email address: $error",
                color = MaterialTheme.colorScheme.error
            )
        }
    }
}
```

The label identifies the field, and the text explains the error instead of relying only on a red border. Avoid duplicating announcements in production by structuring the semantics carefully and testing with a screen reader.

## Chapter recap

Use clear semantics, sufficient contrast, scalable text, generous touch targets, and predictable navigation. Combine automated checks with screen-reader and user testing.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
