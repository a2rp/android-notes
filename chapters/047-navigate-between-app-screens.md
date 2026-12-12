# Chapter 047 - Navigate Between App Screens

## What navigation means

Navigation moves a user between destinations in an app. A destination may be a screen, dialog, or other UI state. Navigation also manages history so the user can return to a previous destination.

A back stack records the destinations the user visited. If the user opens Home, then Lesson List, then Lesson Details, pressing Back usually returns to Lesson List.

## Single Activity and multiple destinations

A common Android design uses one Activity to host several Compose destinations. This avoids creating an Activity for every screen and gives one place to host app-level UI and navigation.

A navigation library can manage routes and the back stack. The exact setup depends on the project and the current library version.

## Define routes

For a small app, route names can be represented clearly:

```kotlin
object Routes {
    const val HOME = "home"
    const val LESSONS = "lessons"
    const val LESSON_DETAIL = "lesson/{lessonId}"
}
```

Routes should be stable and should not include large objects or secret data. Pass a small identifier and load details from a repository.

## Create a navigation host

Illustrative Navigation Compose structure:

```kotlin
@Composable
fun AppNavigation() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = Routes.HOME) {
        composable(Routes.HOME) {
            HomeScreen(onOpenLessons = { navController.navigate(Routes.LESSONS) })
        }
        composable(Routes.LESSONS) {
            LessonListScreen(onLessonSelected = { id ->
                navController.navigate("lesson/$id")
            })
        }
    }
}
```

This example assumes the navigation dependency and imports. For a real detail route, declare and parse the `lessonId` argument using the navigation API configured by the project.

## Handle Back behavior

Use the navigation system's Back behavior rather than manually launching a new screen for every transition. When the user presses Back, the current destination is removed and the previous destination is shown if one exists.

Avoid building duplicate destinations on repeated taps. If appropriate, use navigation options that reuse an existing destination or prevent accidental duplicate navigation.

## Pass small arguments

Pass a stable ID, filter choice, or other small primitive. Load current data at the destination. Validate arguments because saved state, deep links, or external input can be missing or malformed.

Do not pass passwords, large database records, or private data in route strings.

## Navigation and state restoration

A navigation controller can restore parts of the back stack during supported recreation events. Durable app data still belongs in repositories and persistent storage. If a destination is restored, reload its data from the saved identifier or state.

## Questions with solved answers

### 1. What is a back stack?

It is the history of destinations that lets the user return to previous screens.

### 2. Does every Compose destination require an Activity?

No. A single Activity can host multiple destinations.

### 3. What should be passed to a detail destination?

Usually a small stable ID, then load the full authorized record from the repository.

### 4. Why should a route avoid secrets?

Routes can be logged, restored, or shared across component boundaries. Secrets do not belong there.

### 5. What should Back usually do from a details screen?

Remove the current destination and return to the previous list or screen when one exists.

## Exercises with solutions

### Exercise 1: Plan a route

Name routes for a Home screen and a Settings screen.

**Solution:** Use stable names such as `home` and `settings`.

### Exercise 2: Choose navigation data

A detail screen needs one task. Should the route contain the full task or its ID?

**Solution:** Pass a stable task ID and load the full record from the data layer.

### Exercise 3: Avoid duplicate screens

A user taps the same navigation button repeatedly and sees the same screen many times in Back history. What should you investigate?

**Solution:** Review the navigation options and click handling to avoid duplicate destination pushes where appropriate.

### Exercise 4: Handle invalid route input

A deep link contains a malformed task ID. What should the app do?

**Solution:** Validate the argument, show an unavailable or invalid state, and avoid querying with an unsafe value.

## Coding challenge: Build a simple navigation flow

### Task

Design a flow with Home, Lesson List, and Lesson Detail destinations. Selecting an item passes its ID; Back from detail returns to the list. Explain where data is loaded.

### Solved answer

```text
Start destination: home
Home action: navigate to lessons
Lesson list action: navigate to lesson/{id}
Lesson detail: parse and validate id, then ask ViewModel/repository to load lesson
Back from detail: navigation controller pops to lessons
Back from lessons: navigation controller pops to home
```

The list passes only a stable ID. The detail state holder loads authorized data and exposes loading, success, or unavailable state. This keeps routes small and makes data handling testable.

## Chapter recap

- Navigation manages destinations and back history.
- A single Activity can host many screens.
- Use stable routes and pass small arguments.
- Validate route data and load full records from the repository.
- Back behavior should match the user's navigation path.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
