# Chapter 040 - Use State Hoisting and Unidirectional Data Flow

## What is state hoisting?

State hoisting moves state from a child composable to a caller that needs to own or share it. The child receives the current value and a callback for changes. This makes the child reusable and lets one source of truth control the interface.

A common pattern is:

```text
state flows down -> user event flows up
```

The parent sends values to children. Children report actions through callbacks. The parent or state holder updates state, then Compose renders the new values.

## Stateful and stateless versions

A stateful wrapper can own state and delegate UI to a stateless component:

```kotlin
@Composable
fun NameEditor() {
    var name by remember { mutableStateOf("") }
    NameEditorContent(name = name, onNameChange = { name = it })
}

@Composable
fun NameEditorContent(name: String, onNameChange: (String) -> Unit) {
    TextField(value = name, onValueChange = onNameChange)
}
```

`NameEditorContent` is stateless. It receives all current data and reports changes. It can be previewed with different inputs without owning state.

## Hoist state to the lowest common owner

Move state only as high as necessary. If one button and one label share a value, their immediate parent may own it. If several destinations need the value, a screen-level ViewModel or repository may be more appropriate.

Hoisting everything to a global singleton creates unnecessary coupling. Keeping shared state deep inside one child makes other components unable to coordinate. Choose the lowest owner that needs to share the state.

## Use events instead of child mutations

A child should report intent, not reach into a parent object's fields directly. For a selected lesson:

```kotlin
@Composable
fun LessonRow(lesson: Lesson, onSelect: (Long) -> Unit) {
    TextButton(onClick = { onSelect(lesson.id) }) {
        Text(lesson.title)
    }
}
```

The caller decides whether selecting the lesson navigates, opens a dialog, or updates some other state.

## Benefits

- One source of truth reduces conflicting values.
- Stateless components are simpler to preview and test.
- Event flow is clear and predictable.
- Components can be reused in different screens.
- Business rules stay out of small UI controls.

## Common mistakes

- Storing the same value in both parent and child.
- Hoisting state into a global object when only one screen needs it.
- Giving callbacks vague names such as `onAction` when the event can be specific.
- Letting UI code perform repository work directly.
- Updating state from a child by mutating a shared object in place.

## Questions with solved answers

### 1. What does state hoisting mean?

It means moving state to a caller and passing its current value and an update callback down to a child.

### 2. Which direction does state flow?

State values flow down to UI children, while events flow up through callbacks.

### 3. Where should a value be hoisted?

To the lowest common owner that needs to read or update it.

### 4. Why can duplicate parent and child state cause bugs?

The two copies can get out of sync and display conflicting values.

### 5. Should a stateless component decide where navigation goes?

Usually no. It should report an event, and its caller or navigation owner decides the behavior.

## Exercises with solutions

### Exercise 1: Hoist checkbox state

A checkbox child stores its own `checked` value, but a parent needs to show a completed-task count. What should change?

**Solution:** Move the checked state to the parent or a shared state holder. Pass `checked` into the checkbox and report changes through `onCheckedChange`.

### Exercise 2: Choose the owner

A selected tab is used by one screen only. Should it live in a global singleton?

**Solution:** No. Keep it in the screen or its ViewModel unless another part of the app truly needs to share it.

### Exercise 3: Name an event callback

A row reports that its lesson was selected. Suggest a clear callback name.

**Solution:** `onLessonSelected` or `onSelect`, with a lesson ID parameter if the caller needs to identify the item.

### Exercise 4: Identify the flow

A user changes a TextField. What travels upward, and what then travels downward?

**Solution:** The new text value travels upward through the callback. The owner updates state and passes the updated query value down to the TextField.

## Coding challenge: Hoist a rating value

### Task

Create a reusable rating control that receives a current rating from 0 to 5 and reports a new rating. Then write a parent composable that owns the state.

### Solved answer

```kotlin
@Composable
fun RatingControl(rating: Int, onRatingChange: (Int) -> Unit) {
    Row {
        for (value in 1..5) {
            TextButton(onClick = { onRatingChange(value) }) {
                Text(if (value <= rating) "★" else "☆")
            }
        }
    }
}

@Composable
fun RatingScreen() {
    var rating by remember { mutableIntStateOf(0) }
    Column {
        RatingControl(rating = rating, onRatingChange = { rating = it })
        Text("Rating: $rating of 5")
    }
}
```

The parent owns the value. The control receives it and reports changes, so it does not keep a second competing rating.

## Chapter recap

- Hoist state to a common owner when multiple composables need it.
- Pass state downward and send events upward.
- Keep the state owner as low as possible while meeting sharing needs.
- Stateless components are easier to reuse, preview, and test.
- Avoid duplicate state and direct child mutation of parent-owned data.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
