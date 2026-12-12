# Chapter 105 - Handle Compose Gestures, Drag, Swipe, and Scrolling

Compose components provide tested interaction behavior and accessibility semantics. Prefer a high-level component such as `Button`, `clickable`, or `draggable` before implementing raw pointer input. Use a custom gesture only when standard interactions do not meet the feature need.

## Common interactions

- `clickable` handles a tap and adds click semantics.
- `combinedClickable` can support click and long-click behavior.
- `draggable` tracks movement along one axis.
- `scrollable` detects scroll deltas when building a custom scrolling container.
- `pointerInput` gives low-level access for gestures such as custom multi-touch.

A `LazyColumn` already handles scrolling. Do not add another gesture detector to duplicate its behavior.

## Drag state with `draggable`

```kotlin
@Composable
fun DragCard() {
    var offsetX by remember { mutableFloatStateOf(0f) }
    Box(
        Modifier
            .offset { IntOffset(offsetX.roundToInt(), 0) }
            .draggable(
                orientation = Orientation.Horizontal,
                state = rememberDraggableState { delta -> offsetX += delta }
            )
            .size(120.dp)
            .background(MaterialTheme.colorScheme.primary)
    )
}
```

The `draggable` modifier reports deltas but does not automatically provide a complete accessible draggable control or settling behavior. A production interaction should clamp movement, support cancellation, expose meaningful semantics, and animate to valid positions.

## Raw pointer input

Use `pointerInput` for gestures that are not represented by higher-level modifiers. Pointer input is lower-level, so the app owns more details such as touch slop, pointer cancellation, consumption, and accessibility actions.

```kotlin
Modifier.pointerInput(Unit) {
    detectTapGestures(
        onLongPress = { /* show contextual action */ },
        onTap = { /* select item */ }
    )
}
```

Changing a key restarts the gesture detector. Use an appropriate key and avoid capturing stale state.

## Nested scrolling

Nested scrolling coordinates scrollable parents and children, such as a collapsing toolbar above a list. Prefer standard Compose scroll components and nested scroll connections before custom gesture arbitration. Incorrect consumption can make one region steal all movement from another.

## Make gestures accessible

A swipe action should also have a visible or semantic alternative, such as a labeled delete button or a custom accessibility action. Gestures can be hard for users with motor limitations and may be undiscoverable. Provide focus behavior and clear labels.

## Questions with answers

1. **Which should be preferred for a normal button tap, `Button` or raw pointer input?** `Button`, because it includes established semantics and interaction behavior.
2. **Does `draggable` decide where an item settles?** No. It reports drag deltas; the app defines bounds and settling behavior.
3. **What is nested scrolling for?** Coordinating scrolling between parent and child containers.
4. **Why provide a button alternative to swipe-to-delete?** Some users cannot perform or discover the gesture.
5. **What can changing a `pointerInput` key do?** Cancel and restart the pointer input block.

## Solved exercises

1. **Implement a standard list.** Use `LazyColumn`; do not manually process pointer movement.
2. **A swipe-only delete is inaccessible.** Add a labeled delete button or custom accessible action.
3. **A drag can move a card off-screen.** Clamp the offset or use a state that settles to defined anchors.
4. **A child list cannot scroll inside a parent.** Review nested scrolling behavior and prefer supported nested scroll integration.

## Solved coding challenge: bounded horizontal drag

```kotlin
@Composable
fun BoundedDragCard() {
    var offsetX by remember { mutableFloatStateOf(0f) }
    val limit = with(LocalDensity.current) { 80.dp.toPx() }

    Box(
        Modifier
            .offset { IntOffset(offsetX.roundToInt(), 0) }
            .draggable(
                orientation = Orientation.Horizontal,
                state = rememberDraggableState { delta ->
                    offsetX = (offsetX + delta).coerceIn(-limit, limit)
                }
            )
            .size(120.dp)
            .background(MaterialTheme.colorScheme.secondary)
    )
}
```

The offset stays within plus or minus 80 dp. To finish the feature, add a labeled action for users who cannot drag and add release behavior that animates the card to a stable position.

## Chapter recap

Use built-in interaction modifiers where possible. Custom gestures require careful state, bounds, cancellation, nested scroll behavior, and accessible alternatives.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
