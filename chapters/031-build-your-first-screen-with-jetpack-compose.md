# Chapter 031 - Build Your First Screen with Jetpack Compose

## Compose describes interface from code

Jetpack Compose is a UI toolkit for building Android interfaces with Kotlin. Instead of describing every visual element in a separate layout file, you write composable functions that describe what the interface should show for current state.

A composable function is marked with `@Composable`. It can call other composable functions to build a screen from smaller parts.

## Host Compose in an Activity

A Compose project commonly calls `setContent` from an Activity:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                WelcomeScreen()
            }
        }
    }
}
```

The template may already provide a theme wrapper. Keep the existing setup unless you have a reason to change it.

## Create a composable screen

```kotlin
@Composable
fun WelcomeScreen() {
    Column {
        Text(text = "Welcome")
        Text(text = "Start with one small lesson today.")
    }
}
```

`Column` arranges children vertically. `Text` displays words. This snippet assumes the Compose UI libraries and imports are present.

## Add spacing and alignment

Modifiers describe layout, drawing, interaction, and other behavior for a composable:

```kotlin
@Composable
fun WelcomeScreen() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Welcome")
        Text(text = "Your learning plan is ready")
    }
}
```

Modifier order matters. Here the column fills available space, then applies padding. Use a consistent spacing scale and test on narrow screens.

## Add an action

```kotlin
@Composable
fun WelcomeScreen(onStart: () -> Unit) {
    Column {
        Text(text = "Ready to study?")
        Button(onClick = onStart) {
            Text(text = "Start")
        }
    }
}
```

The function receives an event callback. It does not decide what navigation or data operation happens. The caller owns that decision.

## A small counter screen

```kotlin
@Composable
fun TapCounter() {
    var count by remember { mutableIntStateOf(0) }

    Column {
        Text(text = "Taps: $count")
        Button(onClick = { count++ }) {
            Text(text = "Add")
        }
    }
}
```

Compose observes the state value. When a click changes it, Compose recomposes the parts that depend on that state. This `remember` state is temporary and does not automatically survive all recreation or process death.

## Keep UI functions focused

A screen can be split into smaller composables:

```kotlin
@Composable
fun StudyHeader(title: String, subtitle: String) {
    Column {
        Text(text = title)
        Text(text = subtitle)
    }
}
```

A focused component can be reused and previewed independently. Pass values in and events out instead of hiding global state inside UI functions.

## Questions with solved answers

### 1. What does `@Composable` mark?

It marks a function that participates in describing Compose UI.

### 2. What does `Column` do?

It lays out child composables vertically.

### 3. How does a button communicate a user action?

Its `onClick` callback is invoked when the user activates it.

### 4. Is `remember` durable storage?

No. It stores UI state for composition lifetime and does not replace saved state or persistent storage.

### 5. Why pass a callback into a screen?

It keeps the screen focused on UI while the caller decides what the action should do.

## Exercises with solutions

### Exercise 1: Create a title

Write a composable that shows the title `My Study Plan`.

**Solution:**

```kotlin
@Composable
fun StudyPlanTitle() {
    Text(text = "My Study Plan")
}
```

### Exercise 2: Arrange two items horizontally

Which layout composable should you choose for two elements in a row?

**Solution:** Use `Row`.

### Exercise 3: Add a callback

Create a button that calls an `onSave` callback when tapped.

**Solution:**

```kotlin
@Composable
fun SaveButton(onSave: () -> Unit) {
    Button(onClick = onSave) {
        Text("Save")
    }
}
```

### Exercise 4: State after taps

A counter starts at 2 and increments once per tap. What value appears after five taps?

**Solution:** 7, because 2 plus 5 is 7.

## Coding challenge: Build a lesson welcome card

### Task

Create a composable that receives a lesson title, duration, and start callback. Show the title and duration and provide a Start button.

### Solved answer

```kotlin
@Composable
fun LessonWelcomeCard(
    title: String,
    durationMinutes: Int,
    onStart: () -> Unit
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text(text = title, style = MaterialTheme.typography.headlineSmall)
        Text(text = "$durationMinutes minutes")
        Button(onClick = onStart) {
            Text(text = "Start lesson")
        }
    }
}
```

For a `LessonWelcomeCard("Compose basics", 25) { }`, the screen shows the title, `25 minutes`, and a button. The caller supplies the real action callback.

## Chapter recap

- Compose builds Android UI with Kotlin composable functions.
- `setContent` hosts Compose inside an Activity.
- Layout composables arrange smaller UI pieces.
- Modifiers add sizing, spacing, alignment, and behavior.
- Pass data into composables and user actions out through callbacks.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
