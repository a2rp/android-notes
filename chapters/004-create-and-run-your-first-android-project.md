# Chapter 004 - Create and Run Your First Android Project

## The goal of a first project

The first project is a small, working app that you can run and change safely. The goal is not to build a complete product. The goal is to understand the path from project template to running screen:

```text
create project -> sync -> build -> install -> launch -> edit -> run again
```

When each stage works, later problems are easier to diagnose because you know the environment was already functional.

## Create a starter project

1. Open Android Studio and choose the option to create a new project.
2. Select a simple phone or tablet template that uses Kotlin.
3. Give the project a clear name such as `FirstAndroidApp`.
4. Choose a package identifier appropriate for a practice project, for example `com.example.firstandroidapp`.
5. Select the minimum platform setting supplied by the template unless you have a specific compatibility requirement.
6. Finish project creation and wait for Gradle sync to complete.
7. Start an emulator or connect an authorized test device.
8. Run the starter project and confirm the app opens.

Templates change over time, so the exact labels and starter code may differ. Read each setting before changing it. A package identifier should be stable once an app is distributed.

## Build, install, and launch are different

- **Build**: compile source and package app files.
- **Install**: copy the built package onto a target device.
- **Launch**: start the app and display its initial experience.

A successful build does not prove installation succeeded. An installed app can still crash on launch. Check each stage separately when troubleshooting.

## Make one small Compose screen

A Compose screen is described with composable functions. A minimal example might look like this inside a Compose-enabled project:

```kotlin
@Composable
fun WelcomeScreen() {
    Column {
        Text(text = "My first Android app")
        Text(text = "I am learning one step at a time.")
    }
}
```

The project template provides the surrounding Activity, Compose setup, and imports. `Column` places child elements vertically. Each `Text` displays a string. Keep the UI function focused on describing the screen.

To change the screen, edit one string:

```kotlin
Text(text = "Welcome to my study tracker")
```

Run the app again and check that the new text appears. This verifies the edit was built and installed.

## Add a button with state

Here is a small example of an interactive Compose screen:

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableIntStateOf(0) }

    Column {
        Text(text = "Count: $count")
        Button(onClick = { count += 1 }) {
            Text(text = "Add one")
        }
    }
}
```

`remember` keeps the state during recomposition. `mutableIntStateOf` stores an integer state value. Clicking the button increments it, and the displayed text updates. This simple state is not automatically saved through every process death. Later chapters explain saved state and longer-term persistence.

## Run and inspect the app

When you press Run, select the intended device. Observe:

- whether the build completes;
- whether installation completes;
- whether the app opens;
- whether the screen matches your expectation;
- what happens when you tap controls or rotate the device.

For example, if a counter increases after each tap, interaction works. Rotate the emulator and see whether its state is retained. If it resets, that reveals a lifecycle or state-saving question to address later.

## Read build output

Build output often contains several informational lines and warnings. Find the first error that describes an actual failure. Common categories include syntax errors, missing dependencies, unavailable SDK components, and code that calls an API incorrectly.

Example:

```text
Unresolved reference: mutableIntStateOf
```

Possible causes include a missing import, using an incompatible Compose setup, or placing the code in a project that does not include the required Compose libraries. Confirm the project template and imports before changing unrelated build settings.

## Small project habits

- Keep a known-good version before larger edits.
- Change one feature at a time and run again.
- Use meaningful names such as `WelcomeScreen` instead of `Screen1`.
- Keep UI text and app logic readable.
- Do not place passwords, secret keys, or private data in source code.
- Test a narrow screen and a wider screen as the UI grows.

## Questions with solved answers

### 1. What does the build step do?

It compiles and packages project source and resources into an app artifact.

### 2. What is the difference between installing and launching?

Installing places the package on the device. Launching starts the app so a user can interact with it.

### 3. Why start from a template?

A template supplies the basic project configuration and starter code so a learner can first verify the development environment.

### 4. What does `Column` do in Compose?

It places its child UI elements vertically.

### 5. Is `remember` persistent storage?

No. It keeps state through recomposition while the composition remains. It does not replace saved state or a database for information that must survive longer lifetimes.

## Exercises with solutions

### Exercise 1: Classify the failure

The build succeeds, but the app never appears on the emulator. Which stages should you inspect next?

**Solution:** Inspect installation and launch output. Confirm the selected device is running and check for a crash or install error.

### Exercise 2: Predict the counter

Starting at zero, the user taps `Add one` four times. What does the label show?

**Solution:** It shows `Count: 4`, because each tap adds one to the state value.

### Exercise 3: Improve a label

Change `Text(text = "Hello")` to greet a learner named Noor.

**Solution:**

```kotlin
Text(text = "Hello, Noor!")
```

### Exercise 4: Find the first useful error

The output shows a warning, then an unresolved reference error, then several follow-up failures. Which message should you investigate first?

**Solution:** Investigate the unresolved reference first. Later failures may result from that missing symbol. The warning may be unrelated.

## Coding challenge: Build a welcome and tap counter

### Task

Write a Compose screen that shows a greeting, displays a tap count starting at zero, and increments the count when a button is pressed. Include the expected count after three taps.

### Solution

```kotlin
@Composable
fun WelcomeCounterScreen() {
    var taps by remember { mutableIntStateOf(0) }

    Column {
        Text(text = "Welcome, Noor!")
        Text(text = "Button taps: $taps")
        Button(onClick = { taps++ }) {
            Text(text = "Tap me")
        }
    }
}
```

After three taps, the label reads:

```text
Button taps: 3
```

The example assumes a Compose project with the relevant imports and theme already configured. `taps++` increases the current integer by one and Compose redraws the text that reads that state.

## Chapter recap

- Start with a small template and run it before making changes.
- Build, install, and launch are separate stages.
- Compose functions describe UI, and state drives interactive updates.
- `remember` is useful for simple UI state but is not durable storage.
- Change one thing at a time and inspect the first meaningful error.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
