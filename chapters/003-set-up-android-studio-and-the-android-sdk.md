# Chapter 003 - Set Up Android Studio and the Android SDK

## What you are setting up

To build and run an Android app, you need an editor, platform libraries, build tools, and a test target. Android Studio brings the main project tools together. The Android SDK supplies the platform APIs and command-line tools. An emulator or physical Android device provides a place to run the app.

```text
Android Studio + SDK + project + emulator/device -> running app
```

## Before installation

Check that your computer has enough free disk space and memory for the development environment and one or more emulator images. Emulators can use significant storage and system resources. Close unused virtual devices when you are done.

Use a trusted installer and keep the development tools updated through their supported update process. Avoid downloading random SDK packages or project files from unknown sources.

## Install the development environment

1. Install Android Studio using its standard installer for your operating system.
2. Start Android Studio and follow its setup wizard.
3. Choose the standard setup unless you have a reason to customize it.
4. Let the wizard download the SDK platform and build tools it recommends.
5. Open the SDK Manager to review installed platform versions and tools.
6. Open the Device Manager to create an emulator if you do not have a test device ready.
7. Create a starter project and run it without changes.

The first setup may download large components. Keep a stable network connection and allow the process to finish before starting a project build.

## SDK parts in plain language

- **SDK platform**: APIs for a selected Android version.
- **Build tools**: utilities used to package and inspect an app.
- **Platform tools**: device communication tools used during development.
- **Emulator system image**: Android system software used by a virtual device.
- **Command-line tools**: utilities for SDK management and development tasks.

You do not need to install every Android version at the beginning. Install only versions required by the projects you work on, then add other components when needed.

## Create an emulator

An emulator is a configurable virtual device. You can choose a device profile, screen size, Android system image, and other hardware characteristics.

For a first project:

1. Open Device Manager.
2. Create a virtual device with a common phone profile.
3. Select an installed system image compatible with the project.
4. Finish setup and start the virtual device.
5. Wait for the home screen to appear before running your app.

For example, a small phone profile can test narrow layouts. Later, add a tablet profile to check a wider screen. Emulator behavior is useful but does not replace testing on physical devices.

## Use a physical test device

Use a device you own or are authorized to test. Developer settings and USB debugging expose additional control to a connected computer, so enable them only when needed. Accept a debugging prompt only for a computer you trust. Disconnect or revoke debugging access when finished.

If the device is not detected, check the cable, USB mode, device prompt, operating-system driver requirements, and the device list in Android Studio. Try one change at a time so you can identify the cause.

## Verify the installation with a starter app

Create a minimal project and run it without changing the template. A successful run verifies several parts at once:

- the project can be opened;
- Gradle can configure and build it;
- the selected SDK is available;
- the emulator or device is reachable;
- the app can be installed and launched.

After the first successful run, change one visible piece of text and run the app again. If the change appears, you have completed a useful end-to-end check.

## Understand first build delays

The first build may take longer because Gradle may download plugins and dependencies, and the IDE may index project files. Later builds often reuse cached work. If the build appears idle, inspect its progress and logs before stopping it.

Separate these common problems:

| Symptom | First thing to check |
|---|---|
| Project sync fails | Network access, Gradle message, and required plugin versions |
| Build reports missing SDK | Install the platform or tools named by the error |
| Emulator does not start | Emulator image, system virtualization support, memory, and free disk space |
| Device is not listed | USB connection, debugging approval, and device driver setup |
| App builds but does not launch | Run output, crash details, and selected device state |

Read the first error that explains the failure. Later messages may only be consequences.

## Example setup checklist

```text
[x] Android Studio opens
[x] SDK platform and build tools are installed
[x] One emulator starts successfully
[x] Starter project syncs and builds
[x] App launches on the emulator
[x] A small text change appears after rerunning
```

Do not mark a step complete just because a dialog closed. Confirm the actual build or launch result.

## Questions with solved answers

### 1. What is the difference between Android Studio and the SDK?

Android Studio is the development environment. The SDK contains platform APIs and tools that the environment uses to build and run Android apps.

### 2. Do you need every Android system image installed?

No. Start with a system image for your initial test device and add more when your project or testing needs require them.

### 3. Does a successful build prove the app runs correctly?

No. A build proves the source was packaged successfully. You must also install and launch the app and test its behavior.

### 4. Why might the first build be slower?

The build may need to download dependencies and plugins and the IDE may index the project for the first time.

### 5. Is an emulator enough for all testing?

No. It is useful for repeatable device profiles, but physical devices can reveal real hardware, performance, and manufacturer-specific behavior.

## Exercises with solutions

### Exercise 1: Pick the missing component

Android Studio is installed, but a project says the required SDK platform is missing. What should you do?

**Solution:** Install the platform version named by the build message through the SDK Manager, then sync and build again.

### Exercise 2: Diagnose a missing device

Your phone is connected but is not shown as a run target. Name three checks.

**Solution:** Confirm USB debugging is enabled, accept the device's trust prompt for the connected computer, and check the USB cable/connection. On some systems, verify the required device driver as well.

### Exercise 3: First-run verification

The starter project compiled. What two additional checks show that the app is actually runnable?

**Solution:** Install and launch it on an emulator or physical device, then make a small change and confirm the updated app displays that change.

### Exercise 4: Install fewer system images

You are learning with one phone emulator. Should you download ten different Android system images now?

**Solution:** No. Install the image needed for the initial project, then add other images when compatibility testing calls for them.

## Coding challenge: Create a setup report

### Task

Write Kotlin code that stores the result of five setup checks and prints a clear report. The checks are IDE opened, SDK installed, emulator started, app built, and app launched.

### Solution

```kotlin
data class SetupCheck(val name: String, val passed: Boolean)

fun printSetupReport(checks: List<SetupCheck>) {
    checks.forEach { check ->
        val result = if (check.passed) "PASS" else "NEEDS WORK"
        println("$result: ${check.name}")
    }
}

fun main() {
    val checks = listOf(
        SetupCheck("Android Studio opened", true),
        SetupCheck("SDK installed", true),
        SetupCheck("Emulator started", true),
        SetupCheck("Starter app built", true),
        SetupCheck("Starter app launched", false)
    )

    printSetupReport(checks)
}
```

Expected output:

```text
PASS: Android Studio opened
PASS: SDK installed
PASS: Emulator started
PASS: Starter app built
NEEDS WORK: Starter app launched
```

The report makes the distinction between a successful build and a successful launch visible.

## Chapter recap

- Android Studio, the SDK, a project, and a test device have separate roles.
- Install only the SDK versions and emulator images you currently need.
- A successful starter app run checks the whole build and install path.
- Emulators and physical devices provide complementary testing.
- Read the first meaningful error and verify behavior after a build.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
