# Chapter 035 - Use Text, Images, Icons, and Buttons

## Display text

Compose `Text` displays a string. Use string resources for user-facing app text so it can be translated and maintained consistently.

```kotlin
Text(
    text = stringResource(R.string.welcome_message),
    style = MaterialTheme.typography.headlineSmall
)
```

Text can wrap to multiple lines. Test long translations and large accessibility font settings. Avoid cutting off important information with a fixed height.

## Load an image resource

A bundled drawable can be displayed with `Image`:

```kotlin
Image(
    painter = painterResource(R.drawable.study_illustration),
    contentDescription = "Learner reading a book",
    modifier = Modifier.size(160.dp),
    contentScale = ContentScale.Fit
)
```

`contentScale` controls how the image fits its bounds. `Fit` shows the entire image; `Crop` fills the bounds while potentially trimming edges. Choose based on the image's purpose.

## Accessibility descriptions

An informative image needs a meaningful content description that communicates its purpose. A decorative image that adds no information can use a null description so screen readers skip it. Do not repeat nearby text unnecessarily.

```kotlin
Image(
    painter = painterResource(R.drawable.decorative_line),
    contentDescription = null
)
```

Icons that act as buttons need an accessible label. An icon alone may not explain its action.

## Use an icon

```kotlin
Icon(
    imageVector = Icons.Default.Favorite,
    contentDescription = null
)
```

When an icon is inside a button with a visible text label that already states its action, the icon can often be decorative. For an icon-only button, provide a clear label through the button's semantics.

## Buttons and actions

Material buttons provide interaction and semantics:

```kotlin
Button(onClick = onSave) {
    Icon(Icons.Default.Save, contentDescription = null)
    Spacer(Modifier.width(8.dp))
    Text(stringResource(R.string.save_button))
}
```

Use distinct styles for primary, secondary, and destructive actions. Destructive actions may need confirmation when the result is hard to undo. Disable a button only when there is a clear reason, and tell the user what action is needed to enable it.

## Button variants

Material offers different visual emphasis levels, such as filled, outlined, and text buttons. Use stronger emphasis for the primary action and lighter treatment for secondary actions. Do not communicate importance by color alone.

## Loading remote images

Remote images require network loading, caching, error handling, and placeholders. Use a maintained image-loading library appropriate to the project rather than blocking the main thread or manually decoding a large image in a composable. Show a placeholder while loading and a fallback when loading fails.

## Questions with solved answers

### 1. When should an image have a content description?

When it conveys useful information that is not already communicated by nearby text.

### 2. When can an image's description be null?

When the image is purely decorative and should not be announced.

### 3. What should an icon-only button provide?

A clear accessible label describing the action.

### 4. What does `ContentScale.Crop` do?

It fills the target bounds while possibly trimming part of the image.

### 5. Should a remote image load synchronously on the UI thread?

No. Use asynchronous loading with a placeholder and an error fallback.

## Exercises with solutions

### Exercise 1: Choose image semantics

A decorative background shape adds no new information. What content description should it use?

**Solution:** `null`, so assistive technology can skip it.

### Exercise 2: Label an icon button

An icon-only button opens settings. What label should it expose?

**Solution:** A concise accessible label such as `Open settings`.

### Exercise 3: Choose image scaling

A profile photo should fill a square avatar even if edges are cropped. Which scale is appropriate?

**Solution:** `ContentScale.Crop`.

### Exercise 4: Make a loading action clear

A Save button is disabled while saving. What should the UI communicate?

**Solution:** Show a visible progress indicator or status text such as `Saving...`, and prevent duplicate submissions until the operation completes.

## Coding challenge: Build an accessible lesson header

### Task

Create a header with an informative course image, a title, a subtitle, and a button that calls `onOpen`. Keep the image description meaningful and the action labeled.

### Solved answer

```kotlin
@Composable
fun CourseHeader(
    title: String,
    subtitle: String,
    onOpen: () -> Unit
) {
    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Image(
            painter = painterResource(R.drawable.course_cover),
            contentDescription = "Cover illustration for $title",
            modifier = Modifier
                .fillMaxWidth()
                .height(160.dp),
            contentScale = ContentScale.Crop
        )
        Text(title, style = MaterialTheme.typography.headlineSmall)
        Text(subtitle, style = MaterialTheme.typography.bodyMedium)
        Button(onClick = onOpen) {
            Text("Open $title")
        }
    }
}
```

The description conveys the image's relationship to the course, and the button text states the action. In a real app, visible strings should be resources and long titles should remain readable.

## Chapter recap

- Use Text for readable content and resource-backed strings.
- Choose image scaling based on whether the full image or a filled area matters.
- Give informative images and icon-only actions useful accessibility labels.
- Use Material buttons to get familiar semantics and interaction behavior.
- Handle remote image loading asynchronously with placeholders and fallbacks.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
