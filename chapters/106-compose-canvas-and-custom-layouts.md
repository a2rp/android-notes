# Chapter 106 - Draw with Compose Canvas and Build Custom Layouts

Compose includes standard layouts for most interfaces. Use a custom `Layout` or `Canvas` only when existing components cannot express the design clearly. Low-level components require the app to manage measurement, drawing, semantics, and accessibility.

## Draw a simple chart with Canvas

```kotlin
@Composable
fun ProgressRing(progress: Float, modifier: Modifier = Modifier) {
    val safeProgress = progress.coerceIn(0f, 1f)
    Canvas(modifier.size(120.dp)) {
        val stroke = 12.dp.toPx()
        drawArc(
            color = Color.LightGray,
            startAngle = -90f,
            sweepAngle = 360f,
            useCenter = false,
            style = Stroke(width = stroke)
        )
        drawArc(
            color = Color(0xFF3568D4),
            startAngle = -90f,
            sweepAngle = 360f * safeProgress,
            useCenter = false,
            style = Stroke(width = stroke, cap = StrokeCap.Round)
        )
    }
}
```

Canvas draws pixels but does not automatically expose the chart meaning to accessibility services. Add a semantic description such as “Progress 60 percent” on the component and test it.

## Reuse expensive drawing work

If drawing requires expensive calculations, calculate or cache paths carefully rather than rebuilding them unnecessarily on every draw. Keep drawing functions free of unrelated state changes. State changes that affect the drawing should be explicit inputs.

## Understand custom measurement

A custom `Layout` measures children with constraints, decides each child's size and position, then places them. Each measurable must be measured exactly once in a measure pass unless using APIs specifically designed for multiple measurement.

```kotlin
@Composable
fun TwoColumnLayout(first: @Composable () -> Unit, second: @Composable () -> Unit) {
    Layout(content = { first(); second() }) { measurables, constraints ->
        val columnWidth = constraints.maxWidth / 2
        val childConstraints = constraints.copy(
            minWidth = 0,
            maxWidth = columnWidth
        )
        val placeables = measurables.map { it.measure(childConstraints) }
        val height = placeables.maxOfOrNull { it.height } ?: 0
        layout(constraints.maxWidth, height) {
            placeables.getOrNull(0)?.placeRelative(0, 0)
            placeables.getOrNull(1)?.placeRelative(columnWidth, 0)
        }
    }
}
```

This small example forces two equal-width columns. A production layout should handle unbounded constraints, minimum sizes, right-to-left layout direction, and children that need different heights or wrapping.

## Semantics for custom UI

Expose the meaning and interactions of custom controls using `Modifier.semantics`. A chart might expose a progress range; a custom calendar should make each date and selection understandable. Do not rely on color or drawing alone to communicate state.

## Questions with answers

1. **When should a custom Canvas be used?** When standard composables cannot clearly represent a custom visual such as a chart.
2. **Does Canvas automatically expose its drawing to a screen reader?** No. Add semantics describing meaning and interaction.
3. **What are the main steps in a custom Layout?** Measure children, choose the parent size, then place children.
4. **Why should ordinary UI prefer standard layout components?** They already handle common measurement, semantics, and accessibility behaviors.
5. **What does `coerceIn(0f, 1f)` do?** It clamps progress to a valid zero-to-one range.

## Solved exercises

1. **A progress value is 1.4.** Clamp it to 1.0 before drawing.
2. **A custom chart is visually clear but screen readers say nothing useful.** Add semantics that describe its value and purpose.
3. **A custom row measures a child twice.** Review the measurement policy and measure each child once in a standard measure pass.
4. **A design is a simple vertical list.** Use `Column` or `LazyColumn` instead of writing a custom layout.

## Solved coding challenge: accessible progress ring

```kotlin
@Composable
fun AccessibleProgressRing(progress: Float) {
    val percent = (progress.coerceIn(0f, 1f) * 100).roundToInt()
    ProgressRing(
        progress = percent / 100f,
        modifier = Modifier.semantics {
            contentDescription = "Study progress"
            stateDescription = "$percent percent complete"
        }
    )
}
```

The visual remains a ring while assistive technology receives a text description. In a production app, expose a range semantic when users can adjust the value, and verify how the target screen reader announces it.

## Chapter recap

Canvas handles custom drawing and `Layout` controls measurement and placement. These APIs are powerful but low-level, so add semantics, support layout direction and constraints, and prefer standard components when they fit.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
