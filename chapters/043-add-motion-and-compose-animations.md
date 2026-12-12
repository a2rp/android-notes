# Chapter 043 - Add Motion and Compose Animations

## Why animate an interface?

Animation can explain a state change, guide attention, and make movement feel continuous. It should support understanding rather than decorate every action. Motion should be brief, purposeful, and respectful of user preferences.

## Animate a simple value

`animate*AsState` is useful when a value should smoothly move toward a new target:

```kotlin
@Composable
fun ExpandingBar(progress: Float) {
    val animatedProgress by animateFloatAsState(
        targetValue = progress.coerceIn(0f, 1f),
        label = "lesson progress"
    )

    LinearProgressIndicator(progress = { animatedProgress })
}
```

When `progress` changes, Compose animates toward the new value. The progress is clamped between zero and one. The exact API signatures can vary by toolkit version, so use the version configured in the project.

## Animate visibility

```kotlin
@Composable
fun HintVisibility(showHint: Boolean) {
    AnimatedVisibility(visible = showHint) {
        Text("You can review this lesson later")
    }
}
```

`AnimatedVisibility` can animate content appearing and disappearing. Avoid making essential content difficult to find through excessive movement or delayed display.

## Animate size or color

Compose provides animation helpers for several value types. Use an animation when a property changes due to state, such as an expanded card height or selected color. Keep state updates as the source of truth; do not manually update animation values on every frame.

## Coordinate several properties

A transition can animate multiple related properties from one state:

```kotlin
val transition = updateTransition(targetState = selected, label = "selection")
val elevation by transition.animateDp(label = "elevation") { isSelected ->
    if (isSelected) 6.dp else 1.dp
}
```

A shared transition helps related visual changes stay synchronized. For a single property, `animate*AsState` is simpler.

## Avoid unnecessary movement

- Animate meaningful state transitions, not every composable.
- Avoid motion that blocks input or hides a critical status.
- Keep movement consistent with expected direction and hierarchy.
- Consider motion sensitivity and system reduced-motion preferences.
- Ensure the final state is understandable even if animation is disabled or skipped.

## Questions with solved answers

### 1. What is a good use for `animateFloatAsState`?

Smoothly move a numeric UI value, such as progress, toward a changed target.

### 2. What does `AnimatedVisibility` do?

It animates content as it enters or leaves visibility based on state.

### 3. Should animation be the source of truth for app data?

No. App state is the source of truth. Animation presents transitions between states.

### 4. Why avoid animating every property?

Excessive motion can distract, slow interaction, and create discomfort without improving understanding.

### 5. What should happen when motion is reduced or skipped?

The final content and action should remain clear and usable.

## Exercises with solutions

### Exercise 1: Choose an animation

A progress bar should smoothly update as completed lessons increase. Which helper is a reasonable starting point?

**Solution:** `animateFloatAsState` targeting the current progress value.

### Exercise 2: Show an optional hint

A help hint should enter and leave when `showHint` changes. Which Compose API fits?

**Solution:** `AnimatedVisibility`.

### Exercise 3: Avoid movement overload

A screen animates every label, icon, background, and layout on each recomposition. What should you do?

**Solution:** Remove animations that do not communicate meaningful state changes and keep only purposeful motion.

### Exercise 4: Clamp progress

What range should normalized progress use, and how can an out-of-range input be handled?

**Solution:** Use 0.0 through 1.0 and clamp the input with `coerceIn(0f, 1f)`.

## Coding challenge: Animate a completion indicator

### Task

Create a composable that accepts completed and total counts, computes safe normalized progress, animates it, and shows a percentage label. Handle a total of zero.

### Solved answer

```kotlin
@Composable
fun AnimatedCompletion(completed: Int, total: Int) {
    val target = if (total <= 0) 0f else {
        (completed.toFloat() / total).coerceIn(0f, 1f)
    }
    val progress by animateFloatAsState(targetValue = target, label = "completion")
    val percent = (target * 100).toInt()

    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        LinearProgressIndicator(progress = { progress })
        Text("$percent% complete")
    }
}
```

For `completed = 3` and `total = 4`, the label is `75% complete`. For zero total it safely displays zero progress. The screen remains meaningful without animation because the label exposes the final value.

## Chapter recap

- Animate state changes to help users understand what changed.
- Use `animate*AsState` for a single target value and transitions for related values.
- Keep motion purposeful, brief, and optional where possible.
- App state remains the source of truth; animation only presents the transition.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
