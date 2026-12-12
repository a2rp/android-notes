# Chapter 001 - Start Your Android Learning Journey

## What Android development means

Android is a software platform used by phones, tablets, watches, televisions, cars, and other devices. An Android app is a program made to run on that platform. Apps can display screens, save information, play sound, communicate over a network, and use device features when the user grants access.

Native Android development means building for Android with its platform tools and libraries. Kotlin is a practical first language for new Android learning. Java is also used in many existing apps and libraries. A modern Android app may use Jetpack Compose for its interface. Older and current projects may also use XML layouts and the View system, so it is useful to recognize both.

## The development toolkit

- **Android Studio** is the main development environment. It helps edit code, manage projects, run apps, and inspect errors.
- **Android SDK** provides platform APIs, build tools, and resources used to create Android apps.
- **Emulator** is a simulated device that can run an app on your computer.
- **Physical test device** is a real phone or tablet. Test on a device you control, and turn off debugging when you no longer need it.
- **Gradle** reads project build configuration, resolves dependencies, and produces an installable app package.
- **Kotlin** describes app behavior. With Compose, Kotlin also describes the user interface.

## A project at a glance

```text
MyFirstApp/
  app/
    src/main/
      AndroidManifest.xml
      kotlin-source-files/
      res/
    build.gradle.kts
  settings.gradle.kts
```

Project templates can organize files differently, but these responsibilities are common:

| Part | Purpose |
|---|---|
| Kotlin source | App logic and, with Compose, UI declarations |
| `res` resources | Images, icons, text, colors, and other packaged assets |
| `AndroidManifest.xml` | App metadata and declarations of components and capabilities |
| Gradle files | Build settings, plugins, and dependencies |
| App package | The built artifact that can be installed on a device |

## Your first Kotlin example

This small console program introduces Kotlin syntax:

```kotlin
fun main() {
    val learnerName = "Maya"
    println("Hello, $learnerName!")
}
```

`fun` declares a function. `main` is the entry point for this console example. `val` declares a value that cannot be reassigned. The text in quotes is a string. `$learnerName` inserts the value into the string. `println` displays a line of output.

Expected output:

```text
Hello, Maya!
```

An Android application does not normally start by calling this console `main` function. Android starts declared components and manages their lifecycles. The example teaches Kotlin basics only.

## Android app components

Android has four foundational component types. Each one has a different job:

1. **Activity**: a user-facing screen or interaction, such as a sign-in screen. A modern app can host many screens inside one Activity.
2. **Service**: work that can continue without a screen being directly visible, subject to platform background-work rules. Media playback is one example.
3. **Broadcast receiver**: a component that responds to a broadcast event declared or sent by the system or an app.
4. **Content provider**: a defined interface for exposing structured data to other app components or authorized apps.

Use a component because its responsibility fits the feature. A simple screen does not need a service. An app should not request unrelated permissions. Background work and shared data should follow platform rules and user expectations.

## Screens have a lifecycle

Android can pause, stop, or recreate a screen when the user navigates, another app takes focus, or the device configuration changes. A simplified Activity lifecycle is:

```text
created -> started -> resumed -> paused -> stopped -> destroyed
```

- **Created**: initialize the screen instance.
- **Started**: the screen becomes visible.
- **Resumed**: the screen is ready for interaction.
- **Paused**: the screen is losing foreground focus.
- **Stopped**: the screen is no longer visible.
- **Destroyed**: this screen instance is removed.

For example, a device rotation can cause a screen to be recreated. Keep important data in a suitable state holder or persistent storage rather than relying on one screen object to live forever.

## A tiny Compose example

```kotlin
@Composable
fun WelcomeMessage(name: String) {
    Text(text = "Welcome, $name!")
}
```

`@Composable` marks a function that describes UI. `name` is an input, and `$name` inserts the value into a string. Calling `WelcomeMessage(name = "Ravi")` displays `Welcome, Ravi!`. A real project also needs the correct Compose imports and a screen host that calls this function.

Compose describes UI from state. When relevant state changes, Compose can update the affected interface. This differs from manually changing every screen element one by one.

## A safe first-project workflow

1. Install Android Studio and the Android SDK.
2. Create a small Kotlin project.
3. Run the starter app on an emulator or a device you control before editing anything.
4. Change one label or message, run again, and observe the result.
5. Read the first relevant build or runtime error and fix it before investigating later messages.
6. Make small saved changes so you can identify what caused a new problem.
7. Request only the device permissions needed for a feature. Explain the need and handle a declined permission gracefully.

## Worked questions

### 1. What does the Android SDK do?

It provides platform APIs and development tools used to build and run Android apps.

### 2. Why use an emulator?

It provides a simulated Android device for running and testing an app without requiring a separate physical device for every test.

### 3. Is Kotlin the only language found in Android projects?

No. Kotlin is a common starting point for new development. Java is still present in many existing projects and libraries.

### 4. What is the manifest for?

It declares important app information and components so the build system and Android platform know about them.

### 5. Does every screen need a separate Activity?

No. One Activity can host multiple app screens. The app's navigation and architecture determine how screens are organized.

### 6. Should a screen assume it will never be recreated?

No. Android may recreate it. Important state should be held or saved appropriately.

### 7. Does a basic calculator need location permission?

No. Location is unrelated to adding numbers, so the calculator should not request it.

## Exercises with solutions

### Exercise 1: Match the project part to its job

Match Kotlin source, resource folder, manifest, and Gradle files to their purposes.

**Solution:** Kotlin source contains behavior and possibly Compose UI. The resource folder stores assets such as images and strings. The manifest declares app information and components. Gradle files describe how the project is built and which dependencies it uses.

### Exercise 2: Choose the component

A user opens an order history screen. What is the best component-level starting point?

**Solution:** A user-facing screen hosted by an Activity. The order data may come from another app layer, but displaying it is UI work.

### Exercise 3: Predict the output

```kotlin
val topic = "Activities"
println("Today: $topic")
```

**Solution:**

```text
Today: Activities
```

The string template inserts the value of `topic`.

### Exercise 4: Identify the unnecessary permission

A flashlight utility needs to turn on the device light. Should it ask for contacts access?

**Solution:** No. Contacts are unrelated to controlling the light. The app should request only the access required by its feature and platform implementation.

### Exercise 5: Explain recreation

Why might a screen need to restore a text field after a device rotation?

**Solution:** The original screen instance may be destroyed and a new one created. The text should be stored in an appropriate state holder or saved state mechanism so the user does not lose it.

## Coding challenge: Design a study tracker

### Task

Create a small model for one study task. Write a function that marks the task complete, then print the title and completion state. Also decide which Android components and permissions the simple tracker needs.

### Solution

```kotlin
data class StudyTask(
    val title: String,
    val isComplete: Boolean
)

fun markComplete(task: StudyTask): StudyTask {
    return task.copy(isComplete = true)
}

fun main() {
    val today = StudyTask(
        title = "Understand Android project files",
        isComplete = false
    )

    val completed = markComplete(today)
    println("${completed.title}: ${completed.isComplete}")
}
```

Expected output:

```text
Understand Android project files: true
```

**Design answer:** An Activity can host the tracker UI and a Compose screen can display the task. A service is not needed because no ongoing background work is required. Location, contacts, and camera permissions are not needed. Use suitable saved state or persistent storage if completion must survive screen recreation or app restarts.

## Chapter recap

- Android apps run on a platform used by many device types.
- Android Studio, the SDK, Kotlin, Gradle, and an emulator form a useful beginner toolkit.
- App components have different responsibilities.
- Activities can host screens, but each screen does not need its own Activity.
- Android manages screen lifecycles, so important state needs a plan.
- Compose is a modern UI approach, while XML and Views remain useful to recognize.
- Ask for only the device permissions that a feature needs.

## Official references

- [Android Developers: Build your first app](https://developer.android.com/courses/android-basics-compose/course) — an official beginner path for Android development.
- [Android Developers](https://developer.android.com/) — platform documentation, tools, and app-development guides.

