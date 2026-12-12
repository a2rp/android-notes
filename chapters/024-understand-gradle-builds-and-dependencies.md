# Chapter 024 - Understand Gradle Builds and Dependencies

## What Gradle does

Gradle is a build system. It reads project configuration, compiles source, processes resources, runs checks, and packages an Android app. Android Studio can trigger Gradle tasks, but the build logic belongs to the project rather than to the editor.

A build can be pictured as:

```text
Kotlin + resources + configuration + dependencies -> build tasks -> app package
```

## Project and module build files

A multi-module project usually has settings for the project and separate build files for modules:

- `settings.gradle.kts` includes modules and configures plugin and dependency repositories.
- A root `build.gradle.kts` can declare plugins or common build conventions.
- `app/build.gradle.kts` configures the app module, its SDK settings, build types, and dependencies.
- A version catalog such as `gradle/libs.versions.toml` can centralize dependency coordinates and plugin aliases.

The exact structure varies. Read the existing project before adding new configuration.

## Plugins and dependencies

A plugin adds build capabilities, such as Android application support or Kotlin compilation. A dependency is a library the app uses at runtime or during tests.

Illustrative module configuration:

```kotlin
dependencies {
    implementation(libs.androidx.core.ktx)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.test.ext)
}
```

`implementation` makes a library available to the module's production code. Test configurations are for test code. The aliases here assume a version catalog that declares them.

## Version catalogs

A version catalog centralizes versions and coordinates. An illustrative entry could look like:

```toml
[versions]
example-lib = "1.2.3"

[libraries]
example-lib = { module = "com.example:example-lib", version.ref = "example-lib" }
```

Use maintained, compatible versions for a real project. Do not copy old version numbers blindly. Check that the library supports the project's Android and Kotlin configuration.

## The Gradle wrapper

The wrapper scripts use the Gradle version selected by the project. This helps team members and automation use the same build version. Run wrapper tasks from the project root, for example:

```text
./gradlew tasks
```

On Windows, the wrapper script is commonly `gradlew.bat`. Use the wrapper instead of relying on an arbitrary system Gradle version.

## Build variants and build types preview

Build types such as `debug` and `release` can use different settings. Product flavors can create additional app variants, such as staging and production. Each variant can affect application ID, endpoints, signing, and included resources. Keep development and production settings deliberate and do not commit secrets in build files.

## Dependency hygiene

Before adding a library:

1. Confirm that the project does not already provide the feature.
2. Check that the dependency is maintained and compatible.
3. Add it to the narrowest appropriate module.
4. Sync and build.
5. Keep only dependencies that are used.
6. Review updates and security advisories as part of maintenance.

A dependency can bring transitive libraries with it. Review what enters the app rather than adding packages casually.

## Troubleshoot sync and build errors

- **Plugin not found**: check plugin repositories, plugin ID, and version catalog alias.
- **Dependency not found**: check repository configuration and coordinate spelling.
- **Version conflict**: inspect the requested versions and align compatible dependencies.
- **SDK missing**: install the required SDK platform or build tools.
- **Compilation error**: read the Kotlin or resource error before changing Gradle settings.

Do not delete caches as a first response to every failure. Read the build output and make a targeted fix.

## Questions with solved answers

### 1. What is a dependency?

A library or module that a project uses to provide functionality.

### 2. Why use the Gradle wrapper?

It selects the project's intended Gradle version and makes local and automated builds more consistent.

### 3. Where do app-specific dependencies usually go?

In the app module's build configuration, unless a shared catalog or convention centralizes them.

### 4. What does `testImplementation` mean?

It makes a dependency available to local test code rather than production app code.

### 5. Should every useful library be added to every module?

No. Add a library only where needed and remove unused dependencies.

## Exercises with solutions

### Exercise 1: Choose a configuration

A library is used only by local unit tests. Which dependency configuration should you look for?

**Solution:** A test-only configuration such as `testImplementation`.

### Exercise 2: Locate app configuration

You need to add a UI library used by the app module. Which build file is the likely place?

**Solution:** The app module build file, commonly `app/build.gradle.kts`, or the project's centralized version catalog plus that module's dependency block.

### Exercise 3: Fix a coordinate typo

A dependency cannot be resolved. Name three checks.

**Solution:** Check the group and artifact names, the requested version, and whether the repository hosting it is configured.

### Exercise 4: Decide whether to commit the wrapper

Should a project usually include its Gradle wrapper scripts and wrapper configuration?

**Solution:** Yes. They help other developers and build systems use the intended Gradle version. Avoid committing machine-specific caches.

## Coding challenge: Audit a dependency list

### Task

A project declares a UI library in production, a unit test library, and a device test library. Write a short dependency block that keeps each library in the correct scope and explain the configuration names.

### Solved answer

```kotlin
dependencies {
    implementation(libs.example.ui)
    testImplementation(libs.example.unitTest)
    androidTestImplementation(libs.example.deviceTest)
}
```

The production UI dependency is available to app code. The unit test dependency is available to local tests. The device test dependency is available to instrumentation tests. These aliases must be declared in the project's version catalog.

## Chapter recap

- Gradle builds and packages the Android project.
- Settings, root configuration, module configuration, and dependency catalogs have different roles.
- Use the wrapper to keep the Gradle version consistent.
- Scope dependencies to production or the appropriate kind of test.
- Diagnose the first relevant build error and avoid adding unused libraries.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
