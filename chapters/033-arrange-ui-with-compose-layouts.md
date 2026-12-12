# Chapter 033 - Arrange UI with Compose Layouts

## The main layout building blocks

Compose provides layout composables for arranging child elements:

- **Column** places children vertically.
- **Row** places children horizontally.
- **Box** stacks or overlays children in the same area.

Choose the layout that matches the visual relationship between elements, then add spacing and alignment deliberately.

## Column

```kotlin
Column(
    modifier = Modifier.padding(16.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    Text("Today's plan")
    Text("Read one chapter")
    Button(onClick = {}) { Text("Start") }
}
```

`spacedBy` applies consistent separation between children. Padding adds space around the Column's content.

## Row

```kotlin
Row(
    modifier = Modifier.fillMaxWidth(),
    horizontalArrangement = Arrangement.SpaceBetween,
    verticalAlignment = Alignment.CenterVertically
) {
    Text("Progress")
    Text("3 of 5")
}
```

The Row uses available width, places children at opposite ends, and aligns them vertically. If content may be long, plan how it wraps or truncates instead of assuming it always fits.

## Box

```kotlin
Box(modifier = Modifier.size(120.dp)) {
    Image(painter = painterResource(R.drawable.book_cover), contentDescription = "Book cover")
    Text(
        text = "New",
        modifier = Modifier.align(Alignment.TopEnd)
    )
}
```

A Box can layer content. Use descriptive content descriptions for informative images and avoid duplicate announcements for decorative elements.

## Fill, size, and constraints

Modifiers such as `fillMaxWidth`, `fillMaxSize`, `width`, `height`, `size`, and `weight` influence how a composable uses the constraints it receives.

```kotlin
Row(Modifier.fillMaxWidth()) {
    Text("Lesson", modifier = Modifier.weight(1f))
    Text("20 min")
}
```

The weighted Text receives remaining horizontal space. A weight modifier must be used within a Row or Column scope. Constraints from a parent still limit the child, so `fillMaxSize` cannot exceed the space provided by its parent.

## Alignment and arrangement

Alignment positions a child within available space. Arrangement controls how multiple children are distributed along a layout's main axis.

```kotlin
Column(
    modifier = Modifier.fillMaxSize(),
    verticalArrangement = Arrangement.Center,
    horizontalAlignment = Alignment.CenterHorizontally
) {
    Text("Nothing to study yet")
    Button(onClick = {}) { Text("Add a lesson") }
}
```

This centers the content inside the available area. For real screens, consider accessibility font sizes, insets, and different screen heights.

## Modifier order

Modifiers are applied in sequence, and order can change results:

```kotlin
Modifier
    .padding(16.dp)
    .background(Color.LightGray)
```

Here padding affects the content area before the background is drawn around the modified element. Reversing modifiers can produce a different background size. Test the visual result rather than relying on assumptions.

## Insets and system bars

Apps should account for status bars, navigation bars, cutouts, and other window insets. Use the layout and edge-to-edge APIs supplied by the project template and platform version. Do not hard-code a fixed top offset to imitate status bar spacing across all devices.

## Questions with solved answers

### 1. Which layout places children vertically?

`Column`.

### 2. Which layout is useful for placing a badge over an image?

`Box`.

### 3. Does `fillMaxSize()` ignore its parent's size?

No. It fills within the constraints available from its parent.

### 4. What does `weight(1f)` do in a Row?

It asks the child to use a share of the remaining horizontal space according to the weights of sibling children.

### 5. Why does modifier order matter?

Each modifier wraps or affects the result of the previous modifier, so the order can change sizing, drawing, and interaction.

## Exercises with solutions

### Exercise 1: Layout a title and subtitle

Place a title above a subtitle with 6 dp between them.

**Solution:**

```kotlin
Column(verticalArrangement = Arrangement.spacedBy(6.dp)) {
    Text("Study plan")
    Text("Three lessons today")
}
```

### Exercise 2: Align an icon and label

Place an icon and text in one horizontal line, centered vertically.

**Solution:** Use a Row with `verticalAlignment = Alignment.CenterVertically` and place the Icon and Text inside it.

### Exercise 3: Center empty-state content

Which arrangement settings center two children vertically and horizontally in a full-size Column?

**Solution:** `verticalArrangement = Arrangement.Center` and `horizontalAlignment = Alignment.CenterHorizontally`, with `Modifier.fillMaxSize()`.

### Exercise 4: Fit a trailing value

A row contains a long lesson title and a short duration. How can the title receive remaining space?

**Solution:** Apply `Modifier.weight(1f)` to the title Text inside the Row and let the duration use its natural width.

## Coding challenge: Build a lesson summary row

### Task

Create a composable with a lesson title, a duration, and a completion badge. The title should use remaining width, the row should align items vertically, and spacing should remain clear.

### Solved answer

```kotlin
@Composable
fun LessonSummaryRow(title: String, duration: String, complete: Boolean) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(text = title, modifier = Modifier.weight(1f))
        Text(text = duration, modifier = Modifier.padding(horizontal = 8.dp))
        if (complete) {
            Text(text = "Done")
        }
    }
}
```

The title receives the flexible space. Duration and status use their content width. A production interface should consider localization, text scaling, and an accessible way to communicate completion.

## Chapter recap

- Use Column, Row, and Box for common relationships.
- Parent constraints limit how large children can become.
- Arrangement and alignment control placement.
- Modifier order can alter layout and drawing.
- Account for insets and large text instead of relying on fixed device assumptions.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
