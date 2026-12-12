# Chapter 049 - Organize an App with a Single Activity

## What single-Activity architecture means

A single-Activity app uses one main Activity as the platform entry point and hosts multiple UI destinations inside it. Navigation changes the content within that Activity instead of starting a new Activity for every app screen.

The Activity still has a lifecycle and platform responsibilities. Individual screens can be composables, fragments, or other UI containers, depending on the project.

## Why teams choose this approach

- Navigation and back-stack behavior can be coordinated in one place.
- Shared app-level UI, such as a navigation rail or bottom bar, can surround destinations.
- Compose screens can be composed directly inside the Activity.
- There are fewer Activity transitions to manage for ordinary in-app navigation.

This is a common approach, not a rule that every app must follow. External entry points, specialized tasks, or existing architecture may require additional Activities.

## A simplified structure

```text
MainActivity
  AppTheme
    AppNavigation
      HomeDestination
      LessonListDestination
      LessonDetailDestination
```

The Activity hosts the Compose root. Navigation controls which destination is displayed. ViewModels and repositories own screen state and data work.

## Keep responsibilities separated

- **Activity**: app window, platform integration, and root UI hosting.
- **Navigation host**: destination graph and back-stack behavior.
- **Composable screen**: displays state and emits user events.
- **ViewModel or state holder**: handles screen state and events.
- **Repository**: loads and saves app data.

Avoid placing all app logic in `MainActivity`. A thin Activity is easier to test and maintain.

## Handle external entry points

A notification, deep link, or launcher action may start the app at a particular destination. Parse and validate incoming data, then route through the navigation owner. Do not assume the normal Home path always ran first.

## Existing multi-Activity apps

An established app may have several Activities. It can migrate gradually by moving related in-app screens into one host while keeping necessary external entry points. Avoid a risky rewrite when incremental changes meet the product need.

## Questions with solved answers

### 1. Does a single-Activity app have only one screen?

No. One Activity can host many destinations.

### 2. Does single Activity remove the Activity lifecycle?

No. The main Activity is still managed by Android and must handle lifecycle behavior.

### 3. Where should database queries live?

In a repository or data layer, invoked by a ViewModel or appropriate state holder, not directly in the Activity.

### 4. Is single-Activity required for every Android app?

No. It is a common design choice. Existing architecture and platform entry needs can justify multiple Activities.

### 5. Why keep the Activity thin?

It separates platform hosting from navigation, screen state, and data responsibilities, making each part easier to test.

## Exercises with solutions

### Exercise 1: Count screens

An app uses one MainActivity with Home, Search, and Details destinations. How many Activities does this design require for those screens?

**Solution:** One Activity can host all three destinations.

### Exercise 2: Assign a responsibility

Where should a screen's loading and error state be handled?

**Solution:** In a screen state holder or ViewModel, with the composable rendering that state.

### Exercise 3: Process a notification route

A notification opens a detail destination. What must the app validate?

**Solution:** Validate the destination identifier and confirm the current user may access the requested data before displaying it.

### Exercise 4: Avoid a rewrite

A working app has several Activities. Must it be completely rewritten to adopt Compose navigation?

**Solution:** No. It can evolve incrementally based on feature requirements and migration risk.

## Coding challenge: Design a single-Activity app tree

### Task

Sketch a study app with Home, Lessons, Lesson Detail, and Settings. Explain which parts belong in the Activity, navigation host, screen state, and repository.

### Solved answer

```text
MainActivity: installs the app theme and calls setContent
AppNavigation: defines Home, Lessons, Detail(id), and Settings destinations
HomeScreen: displays dashboard state and emits open-lessons/settings events
LessonsViewModel: loads list and exposes loading/success/error state
LessonDetailViewModel: loads authorized lesson by ID
LessonRepository: reads and saves lessons from persistent storage or a service
```

The Activity hosts the root. Navigation changes the destination. Screens render state and report events. The repository owns data access. This separation prevents one Activity from becoming the entire application.

## Chapter recap

- A single Activity can host many app destinations.
- Keep platform hosting, navigation, UI, state, and data responsibilities distinct.
- Validate external entry points such as notifications and deep links.
- Existing apps can migrate incrementally; single Activity is a design choice.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
