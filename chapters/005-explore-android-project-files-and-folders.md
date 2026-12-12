# Chapter 005 - Explore Android Project Files and Folders

## Why project structure matters

An Android project groups source code, resources, tests, and build configuration. Knowing where each item belongs makes projects easier to navigate and reduces accidental changes to generated files.

A common app module looks like this:

```text
project-root/
  app/
    src/
      main/
        AndroidManifest.xml
        java/ or kotlin/
        res/
      test/
      androidTest/
    build.gradle.kts
  gradle/
  settings.gradle.kts
  build.gradle.kts
  gradle.properties
```

Templates and project versions can organize files differently. Treat this as a map of common responsibilities rather than a rigid rule.

## The project root

The project root contains settings that apply to the whole project. Common files include:

- **`settings.gradle.kts`**: identifies project modules and configures where plugins or dependencies can be found.
- **Root `build.gradle.kts`**: declares build plugins or shared configuration for modules.
- **`gradle.properties`**: stores build-related properties.
- **Gradle wrapper files**: let the project use a declared Gradle version without requiring a separate manually installed copy.
- **`.gitignore`**: tells version control which generated or local-only files should not be committed.

Do not edit a root configuration file just because its name is unfamiliar. First find which setting is connected to the problem.

## The app module

The `app` module usually contains the installable Android application. A project can also contain library modules or feature modules. Each module can have its own build configuration and source sets.

The app module's `build.gradle.kts` commonly declares:

- Android and Kotlin plugins;
- application ID and SDK settings;
- dependencies;
- build types and variants;
- test configuration.

Changing a dependency or build setting can affect all source that uses the module. Make one change, sync the project, and read any version conflict messages.

## The `src` folder and source sets

The `src` folder groups production code and tests by source set.

- **`src/main`** contains the app code and resources used by normal builds.
- **`src/test`** contains local unit tests that usually run on the development computer.
- **`src/androidTest`** contains tests that run on an Android device or emulator.

Example: a pure Kotlin function that formats a price can often be tested under `src/test`. A test that taps a real screen belongs in an Android UI test source set.

## Source code and package names

Kotlin files live in packages that organize related classes and functions. A package declaration may look like:

```kotlin
package com.example.studytracker.data

data class StudyTopic(val title: String)
```

The `data` package name suggests this file belongs to the data area of the project. Package names should be consistent and readable. Do not put every class into one giant file as an app grows.

## The manifest

`AndroidManifest.xml` tells Android important information about the app and its declared components. It can include the application entry information, activities, services, receivers, providers, and permissions.

A simplified manifest example:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:label="Study Tracker">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

This declares a launchable activity. Exact generated configuration can differ. A component with an intent filter may require an explicit exported setting, depending on platform rules. Do not add a component or permission without understanding its purpose.

## Resources

The `res` directory holds packaged resources. Common folders include:

- `drawable`: drawable assets and vector images;
- `mipmap`: launcher icons;
- `values`: strings, colors, dimensions, and themes;
- `xml`: other structured XML configuration.

Example string resource:

```xml
<resources>
    <string name="app_name">Study Tracker</string>
    <string name="welcome_message">Welcome back</string>
</resources>
```

Using a string resource makes it easier to translate text and keep UI wording organized. Avoid duplicating the same user-facing sentence across many files.

## Generated files and local files

Build output is generated from source. Generated folders such as build output should usually not be edited by hand or committed. Local IDE settings may also vary by person. A `.gitignore` file helps prevent generated output, secrets, and machine-specific files from entering the repository.

Never commit credentials, private signing keys, or secret tokens. Store them through a secure local or CI configuration mechanism appropriate for the project.

## Trace a change through the project

Suppose you want to change the app name shown to users:

1. Find the app name string resource or current manifest label.
2. Change the appropriate resource value.
3. Build and run the app.
4. Confirm the label appears where expected.

Suppose you want to change a screen's button text:

1. Find the composable or layout that creates the button.
2. Find the displayed text or string resource.
3. Change the text in one place.
4. Rebuild and inspect the screen.

## Questions with solved answers

### 1. Where does normal app source code usually live?

Under the main source set, commonly `app/src/main`.

### 2. Where do local unit tests commonly live?

Under `src/test` for the module.

### 3. Where do tests that need an Android device commonly live?

Under `src/androidTest`.

### 4. What is the manifest responsible for?

It declares essential app information and Android components, and may declare capabilities such as permissions when required.

### 5. Should generated build output be manually edited?

No. Generated files come from source and build configuration. Change the source or configuration instead.

### 6. Why use string resources?

They centralize user-facing text and make translation and consistent wording easier.

## Exercises with solutions

### Exercise 1: Find the right place

You need to change a Compose screen's title. Where should you look first?

**Solution:** Search the Kotlin source for the composable that displays the title, then inspect whether the text comes from a string resource.

### Exercise 2: Choose a test source set

Where would you place a test for a pure function that converts minutes into hours and minutes?

**Solution:** Usually in the local unit test source set, such as `src/test`, because the function does not need an Android device.

### Exercise 3: Avoid committing generated files

Your version control status shows a large build output folder after running the app. Should you add it to the repository?

**Solution:** Usually no. Check the project's ignore rules and keep generated build output out of version control unless there is a deliberate project-specific reason.

### Exercise 4: Locate a launch component

The app installs, but tapping its icon does not open the expected Activity. Which project file should you inspect first?

**Solution:** Inspect the manifest and the Activity's launcher declaration, then check runtime logs for a launch failure.

## Coding challenge: Map feature files

### Task

For a study tracker feature, identify a sensible location for each item: a `StudyTask` model, the Compose screen, the app name, a unit test for a pure sorting function, and a device-based UI test.

### Solved answer

```text
StudyTask model: app/src/main/.../data/StudyTask.kt
Compose screen: app/src/main/.../ui/StudyTaskScreen.kt
App name: app/src/main/res/values/strings.xml
Pure sorting test: app/src/test/.../StudyTaskSortingTest.kt
Device UI test: app/src/androidTest/.../StudyTaskScreenTest.kt
```

The exact package path depends on the project. The key is to group production code, resources, local tests, and device tests by purpose.

## Chapter recap

- Project root configuration and app module configuration have different scopes.
- Main code, local unit tests, and device tests use separate source sets.
- The manifest declares app information and Android components.
- Resources keep reusable assets and user-facing text organized.
- Do not edit generated files or commit secrets and machine-specific output.

## References

- [Android Developers documentation](https://developer.android.com/guide); [Android app fundamentals](https://developer.android.com/guide/components/fundamentals)
