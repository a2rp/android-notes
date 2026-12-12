# Chapter 037 - Create Reusable Compose Components

## Break a screen into meaningful parts

A screen can be composed from smaller UI functions. A reusable component should represent a meaningful visual or interaction unit, such as a lesson card, search field, progress indicator, or confirmation row.

Avoid splitting every single Text into a component without a reason. Good boundaries improve reuse, testing, and readability.

## Pass data in and events out

A reusable composable should usually receive the data it displays and callbacks for user actions:

```kotlin
@Composable
fun LessonRow(
    title: String,
    isComplete: Boolean,
    onToggle: () -> Unit,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier.fillMaxWidth(),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(title, modifier = Modifier.weight(1f))
        Checkbox(checked = isComplete, onCheckedChange = { onToggle() })
    }
}
```

The row does not store its own duplicate completion value. It displays the value passed by its parent and reports an event when the user changes it.

## Stateless and stateful composables

A **stateless composable** receives all needed state and callbacks. It is easier to preview and test.

A **stateful composable** owns a local state value, often as a convenience wrapper. It can call a stateless version internally.

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }
    CounterContent(count = count, onAdd = { count++ })
}

@Composable
fun CounterContent(count: Int, onAdd: () -> Unit) {
    Column {
        Text("Count: $count")
        Button(onClick = onAdd) { Text("Add") }
    }
}
```

The first function owns state. The second only displays inputs and reports actions.

## Accept a Modifier

Reusable composables should commonly accept a `modifier` parameter and apply it to the root UI element:

```kotlin
@Composable
fun SectionTitle(text: String, modifier: Modifier = Modifier) {
    Text(text = text, modifier = modifier)
}
```

This allows a parent to add placement, size, test tags, or semantics without requiring a new component version.

## Use semantic names and parameters

Prefer `LessonCard(title, durationMinutes, onOpen)` over generic parameters like `value1` and `action`. Use named arguments for calls with several values:

```kotlin
LessonCard(
    title = lesson.title,
    durationMinutes = lesson.duration,
    onOpen = { openLesson(lesson.id) }
)
```

## Reuse without over-generalizing

A component used twice may deserve reuse if it has a shared visual meaning. Avoid building a highly configurable component with dozens of optional flags before there is a real need. Start with the common case and extract variations as the product reveals them.

## Preview and test components

Compose previews can help inspect a component with sample inputs. Keep preview values representative, including long text, empty values, and completed or error states. UI tests can verify content and user actions.

## Questions with solved answers

### 1. What does a stateless composable do?

It receives state as parameters, renders it, and reports events through callbacks without owning the source of truth.

### 2. Why pass an `onClick` callback into a component?

It lets the parent decide what the action does while the component focuses on displaying and reporting the interaction.

### 3. Where should a reusable composable apply its modifier?

Usually to the root element so the caller can control the component's placement and outer behavior.

### 4. Should every repeated Text become its own composable?

No. Extract components when they represent a meaningful reusable unit or improve clarity.

### 5. Why avoid too many configuration flags?

They create complex combinations that are difficult to understand, test, and maintain.

## Exercises with solutions

### Exercise 1: Make a reusable badge

Create a composable that accepts a label and a modifier.

**Solution:**

```kotlin
@Composable
fun StatusBadge(label: String, modifier: Modifier = Modifier) {
    Text(text = label, modifier = modifier)
}
```

A real badge can add shape, color, and accessibility semantics.

### Exercise 2: Remove duplicated state

A row stores `checked` internally while the parent also stores `checked`. What is the problem?

**Solution:** There are two sources of truth that can disagree. Pass the parent's state into the row and report changes through a callback.

### Exercise 3: Name parameters

Improve `Card("Compose", 20, {})` for readability.

**Solution:**

```kotlin
LessonCard(title = "Compose", durationMinutes = 20, onOpen = {})
```

### Exercise 4: Decide whether to extract

A button with the same label and behavior appears in six screens. What can improve consistency?

**Solution:** Create a shared button composable if it represents the same action style and behavior, then pass its label and callback as inputs.

## Coding challenge: Make a stateless progress card

### Task

Create a composable for a course title, completed count, total count, and continue callback. The card must not own progress state.

### Solved answer

```kotlin
@Composable
fun CourseProgressCard(
    title: String,
    completed: Int,
    total: Int,
    onContinue: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(title, style = MaterialTheme.typography.titleLarge)
        Text("$completed of $total lessons complete")
        Button(onClick = onContinue) {
            Text("Continue learning")
        }
    }
}
```

The parent owns the progress values and decides what `onContinue` does. The component receives all data it needs to render.

## Chapter recap

- Extract components around meaningful visual and interaction responsibilities.
- Pass state in and events out.
- Stateless components are easier to reuse and test.
- Accept a Modifier and apply it to the root element.
- Keep component APIs focused and avoid speculative configuration.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
