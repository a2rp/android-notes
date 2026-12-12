# Chapter 025 - Run Apps on Emulators and Physical Devices

## Choose a test target

An app runs on an Android target: a virtual device or a physical device. Both are valuable. Emulators make it easy to test different screen sizes and platform versions. Physical devices reveal real hardware behavior, manufacturer differences, sensor availability, and performance under ordinary use.

## Start an emulator

1. Open the device manager in the development environment.
2. Select a virtual device profile, such as a phone or tablet.
3. Select an installed Android system image supported by the project.
4. Start the virtual device and wait for its home screen.
5. Choose it in the run target menu and start the app.

A first boot can take longer than later starts. Close unused emulators if the computer is low on memory or disk space.

## Run on a physical device

Use a device that you control or are authorized to test. Typical steps:

1. Enable developer options on the device.
2. Enable USB debugging only when you need it.
3. Connect the device with a data-capable cable or approved wireless debugging setup.
4. Approve the debugging prompt only for your trusted computer.
5. Select the device in the development environment and run the app.
6. Disable debugging or revoke the computer's authorization when finished if it is no longer needed.

The exact menu labels can differ by device version and manufacturer.

## Check the selected target

Before running, verify:

- the device is online and unlocked;
- the installed system image is ready;
- the selected app configuration is correct;
- the target meets the project's minimum platform level;
- the app variant is the one you intend to test.

If multiple devices are connected, ensure the run target matches the scenario you are testing.

## Build, install, and launch feedback

Observe each stage separately:

- build output shows compilation and packaging;
- install output shows whether the app was copied to the device;
- runtime output shows whether the app started or crashed.

A message saying `BUILD SUCCESSFUL` does not prove the UI behaves correctly. Open the app, use its controls, and check expected results.

## Use device logs carefully

Logs can help locate crashes and runtime events. Filter by app process or a known tag and focus on the time the issue occurred. Avoid logging passwords, tokens, or private user content.

When a crash occurs:

1. reproduce the crash with a clear sequence of actions;
2. find the exception and stack trace for the app process;
3. start at the first app-owned line in the trace;
4. identify the invalid assumption or input;
5. fix and rerun the same steps.

## Test several conditions

A useful first test matrix might include:

| Condition | Example check |
|---|---|
| Narrow phone screen | Text and buttons fit without overlap |
| Large screen | Content uses space intentionally |
| Rotation or resizing | Important state remains understandable |
| Offline mode | Network-dependent screen shows a useful state |
| Permission denied | Unrelated screens still work |
| Older supported platform | App handles unavailable APIs safely |
| Slow device | Loading indicators and interactions remain reasonable |

Not every test requires every device. Choose cases that can reveal real risks in the feature.

## Questions with solved answers

### 1. Does an emulator replace physical device testing?

No. Emulators are useful and repeatable, while real devices reveal hardware and manufacturer behavior that a virtual device may not represent.

### 2. What should you verify after a successful build?

Confirm installation, launch, screen behavior, and key interactions on the selected target.

### 3. Why is debugging approval important?

USB debugging grants a connected computer additional control over the device. Approve only trusted computers and disable access when no longer needed.

### 4. What log information should not be written?

Passwords, access tokens, and private user content should not be logged.

## Exercises with solutions

### Exercise 1: App not visible

The build succeeds, but the app does not appear on the device. What should you inspect?

**Solution:** Check the install and launch messages, ensure the intended device is online, and inspect runtime logs for a crash.

### Exercise 2: Choose a test profile

You are checking whether a two-pane screen adapts to a tablet. Which target is most useful?

**Solution:** A tablet emulator or physical tablet with a wide display. Also check a phone to ensure the layout still works at narrow widths.

### Exercise 3: Handle a denied permission

A permission-dependent feature is denied during testing. What should you verify?

**Solution:** Ensure the app does not crash, explains the feature limitation when relevant, and allows unrelated features to continue working.

### Exercise 4: Find the crash line

A stack trace contains many platform frames and one line from your app. Where should you start?

**Solution:** Start at the first app-owned line and trace the value or state that caused the failure.

## Coding challenge: Build a test matrix

### Task

Write Kotlin data structures for three test devices and two app scenarios. Print each device and scenario pair so a learner can track coverage.

### Solved answer

```kotlin
data class TestDevice(val name: String, val screen: String)

data class Scenario(val name: String)

fun main() {
    val devices = listOf(
        TestDevice("Small phone emulator", "narrow"),
        TestDevice("Tablet emulator", "wide"),
        TestDevice("Physical phone", "real hardware")
    )
    val scenarios = listOf(
        Scenario("Open home screen"),
        Scenario("Deny location permission")
    )

    for (device in devices) {
        for (scenario in scenarios) {
            println("${device.name} (${device.screen}) - ${scenario.name}")
        }
    }
}
```

This prints six combinations. In a real project, record expected and actual results and prioritize cases according to feature risk.

## Chapter recap

- Emulators and real devices provide complementary test coverage.
- Confirm build, installation, launch, and behavior as separate stages.
- Treat debugging access and logs carefully.
- Test screen sizes, permissions, connectivity, and supported platform versions.
- Reproduce crashes and inspect the first relevant app-owned trace line.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
