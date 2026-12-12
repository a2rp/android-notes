# Chapter 036 - Build Scrolling Lists with LazyColumn and LazyRow

## Why lazy layouts exist

A `Column` composes all of its children. For a short group of fixed content, that is appropriate. For a long or potentially large collection, composing every row at once can waste work. `LazyColumn` and `LazyRow` compose and lay out items as needed while the user scrolls.

- `LazyColumn` scrolls vertically.
- `LazyRow` scrolls horizontally.

## Show a list of values

```kotlin
@Composable
fun TopicList(topics: List<String>) {
    LazyColumn {
        items(topics) { topic ->
            Text(topic, modifier = Modifier.padding(16.dp))
        }
    }
}
```

The `items` block describes each visible item. For a small fixed set of elements, a Column may be simpler. Use a lazy layout for a scrolling collection.

## Use stable keys

When items can be inserted, removed, or reordered, provide a stable unique key:

```kotlin
data class Task(val id: Long, val title: String)

@Composable
fun TaskList(tasks: List<Task>) {
    LazyColumn {
        items(
            items = tasks,
            key = { task -> task.id }
        ) { task ->
            Text(task.title)
        }
    }
}
```

A stable key helps Compose associate item state with the same logical item when the list changes. Do not use the current list index as a key when items may move, because the index can refer to a different task after a reorder.

## Add headers and separators

Lazy layouts support mixed content with `item` and `items`:

```kotlin
LazyColumn {
    item { Text("Today's lessons") }
    items(tasks, key = { it.id }) { task ->
        TaskRow(task)
    }
    item { Text("End of list") }
}
```

Use spacing and separators consistently. Avoid nesting multiple scrollable containers in the same direction without a deliberate design because it can create confusing gesture behavior.

## Empty and loading states

A list should communicate what is happening when it has no items:

```kotlin
when {
    isLoading -> CircularProgressIndicator()
    tasks.isEmpty() -> EmptyTasksMessage()
    else -> TaskList(tasks)
}
```

An empty list can mean no data exists, a filter found no matches, or data has not loaded. Use a message that matches the actual state and give a next action where appropriate.

## Handle item actions

Pass callbacks into row composables instead of giving each row ownership of global state:

```kotlin
@Composable
fun TaskRow(task: Task, onToggle: (Long) -> Unit) {
    Row(verticalAlignment = Alignment.CenterVertically) {
        Text(task.title, modifier = Modifier.weight(1f))
        Checkbox(
            checked = task.isComplete,
            onCheckedChange = { onToggle(task.id) }
        )
    }
}
```

The parent receives the item identifier and updates the source of truth. In a production model, include the completion property and stable key.

## Performance basics

- Keep each item composable focused and reasonably small.
- Use stable keys for reorderable data.
- Avoid expensive calculations directly in each row on every recomposition.
- Do not use `Column` for thousands of items when a lazy layout is appropriate.
- Avoid nesting scroll containers that compete for the same gesture direction.
- Measure performance before adding optimizations.

## Questions with solved answers

### 1. When is a Column suitable instead of a LazyColumn?

For a small fixed group of content that does not need independent scrolling or lazy item creation.

### 2. Why provide stable item keys?

They help preserve the identity of an item when the data is reordered or changed.

### 3. Why is an index a poor key for a reorderable list?

After insertion or reordering, the same index may represent a different logical item.

### 4. What should an empty list show?

A state-appropriate message or action, such as `No lessons yet` or `No results for this search`.

### 5. Can every item render the same global click action without its ID?

It should identify which item was selected, usually by passing a stable ID to the callback.

## Exercises with solutions

### Exercise 1: Choose the layout

A page shows three fixed settings rows and does not scroll. Which layout can be simplest?

**Solution:** A Column with three rows is sufficient.

### Exercise 2: Choose a key

A list of tasks has unique `task.id` values. What should be used as the item key?

**Solution:** `key = { task -> task.id }`.

### Exercise 3: Diagnose duplicate state

A task checkbox changes visually, but reordering the list moves the checked state to another task. What likely went wrong?

**Solution:** The lazy list lacks stable keys or uses positional state. Provide stable task IDs as keys and keep task completion in the source of truth.

### Exercise 4: Design the empty message

A search returned no matching lessons. What message is more accurate than `No lessons exist`?

**Solution:** `No lessons match this search` because the collection may contain lessons that do not match the current query.

## Coding challenge: Build a keyed task list

### Task

Create a lazy list of tasks with stable keys. Each row displays a title and invokes a callback with the task ID when clicked. Show an empty state when there are no tasks.

### Solved answer

```kotlin
data class TaskItem(val id: Long, val title: String)

@Composable
fun TaskList(tasks: List<TaskItem>, onTaskClick: (Long) -> Unit) {
    if (tasks.isEmpty()) {
        Text("No tasks yet", modifier = Modifier.padding(16.dp))
        return
    }

    LazyColumn {
        items(tasks, key = { it.id }) { task ->
            Text(
                text = task.title,
                modifier = Modifier
                    .fillMaxWidth()
                    .clickable { onTaskClick(task.id) }
                    .padding(16.dp)
            )
        }
    }
}
```

A full production row should also expose appropriate semantics and ripple behavior. The stable task ID lets the caller open or update the correct task.

## Chapter recap

- LazyColumn and LazyRow are intended for scrolling collections.
- Use stable unique keys when list items can change order.
- Keep item state in the data source rather than positional UI state.
- Design loading, empty, and error states explicitly.
- Keep scrolling and row behavior predictable and accessible.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
