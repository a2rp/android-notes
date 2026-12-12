# Chapter 002 - Understand the Android Platform and App Ecosystem

## Android is more than a phone operating system

Android is a software platform used across many kinds of devices. A phone, tablet, watch, television, car display, and embedded device can all use Android-based software, but their screens, input methods, power limits, and user expectations differ.

An Android app is packaged software that the operating system installs and runs. The operating system provides shared capabilities such as drawing windows, managing network connections, reading sensors, storing app data, and asking the user about sensitive access.

## A simplified platform picture

Think of the platform in layers:

```text
App UI and app logic
        ↓
Android application APIs and libraries
        ↓
Android system services
        ↓
Device hardware and low-level system components
```

The diagram is a learning model, not a complete implementation map. It helps explain why an app generally asks Android to perform a task instead of controlling hardware directly.

For example, an app can ask a location API for an available location. Android mediates access, device settings, and permission decisions. The app should handle unavailable data or denied permission instead of assuming the request always succeeds.

## Apps, packages, and processes

- An **app project** is the editable source and configuration used to build software.
- An **app package** is the built, installable artifact delivered to a device.
- An **application ID** identifies an app package on a device and during distribution.
- A **process** is the running execution environment for app code. The system can stop a process when it needs resources, so app data that matters must be saved outside temporary memory.
- A **user profile** separates apps and their data for different device users or work profiles.

Do not treat in-memory variables as permanent storage. If a process ends, ordinary variables disappear. Save information that must remain in a database, file, or other suitable persistent store.

## System services and platform APIs

An API is a defined way for one piece of software to request work from another. Android APIs let an app interact with platform features such as notifications, sensors, media, connectivity, and window management.

Examples:

1. A timer app uses time and notification capabilities to remind a user.
2. A music app uses media APIs for playback controls and audio output.
3. A camera app uses camera APIs to preview and capture images.
4. A map app uses location and network capabilities when the user grants access.
5. A messaging app uses storage and connectivity to manage conversations.

The app should request access at the narrowest point needed, explain the user benefit, and provide a useful fallback when permission is refused.

## Android versions and compatibility

Android devices may run different platform versions. An app therefore needs to consider:

- the minimum platform version it supports;
- the SDK level it is built and tested against;
- whether a feature exists on a particular device version;
- screen sizes, hardware differences, and manufacturer variations;
- permission and background behavior changes across releases.

For example, if an app uses an API introduced in a newer Android release, it should check availability or provide an alternative before calling it on older supported devices. A good app avoids crashing just because a feature is missing.

## Device types change the design

### Phone

Usually has a small touch screen and may be used one-handed. Use readable text, reachable controls, and layouts that adapt to narrow widths.

### Tablet or foldable

Has more available space and may change between folded and unfolded states. Do not simply stretch a phone layout. Use the additional space to show useful related content.

### Watch

Has a tiny display and short interaction windows. Prioritize glanceable information and quick actions.

### Television

Often uses a remote or directional controller rather than touch. Focus indicators and navigation order matter.

### Car display

Must minimize distraction. Interactions should be short and appropriate for the driving context.

## User data and permissions

Permissions protect sensitive resources. A permission prompt is a user decision, not a guarantee of access. The user can deny, revoke, or change a permission later.

Good permission behavior follows these steps:

1. Identify the feature that needs access.
2. Explain the reason in plain language at the point the feature is used.
3. Request only the relevant permission.
4. Check the result.
5. If denied, keep the rest of the app usable and explain what the feature cannot do.

Example: a photo picker feature may let a user select an image without granting broad access to every photo. Prefer a limited, user-driven access path when it meets the product need.

## Foreground and background work

Foreground work happens while the user is actively interacting with an app. Background work continues when the app is not currently visible. Mobile devices conserve battery, so background activity is restricted and should be chosen carefully.

- Refreshing a visible screen can be foreground work.
- A user-requested file upload may need carefully managed ongoing work.
- A periodic data refresh can often use a scheduled work API rather than a continuously running service.
- Playing audio in the background needs a media playback design that follows platform expectations.

Do not keep a process busy indefinitely just to make a task convenient. Select the platform mechanism that matches the duration and user visibility of the work.

## Example: choose a platform approach

Suppose a recipe app has these features:

| Feature | Reasonable starting approach |
|---|---|
| Browse saved recipes | UI screen and local data repository |
| Save favorite status | Persistent local storage |
| Search an online catalog | Network request through a data layer |
| Remind the user to cook later | Scheduled work or notification flow, based on timing needs |
| Attach a photo | User-selected image and only the access needed to use it |

The table is a design sketch. Implementation details depend on supported Android versions, timing guarantees, and app requirements.

## Questions with solved answers

### 1. Why does an app use platform APIs instead of directly controlling hardware?

Platform APIs provide a defined, mediated way to use device capabilities while Android manages permissions, compatibility, and shared resources.

### 2. Is an app package the same as its source project?

No. The source project contains editable code and build configuration. The package is a built artifact installed on a device.

### 3. Are ordinary in-memory variables permanent?

No. They exist only while the relevant process and objects remain alive. Persistent information must be saved to an appropriate store.

### 4. What should an app do when a user denies a permission?

It should handle the result without crashing, keep unrelated features usable, and explain the limitation only when relevant.

### 5. Why test different device sizes?

The same screen can have very different usable space and input methods on phones, tablets, watches, televisions, and car displays.

## Exercises with solutions

### Exercise 1: Package or source?

You edit a Kotlin file and then install the result on an emulator. Which item is the editable project and which is the installable artifact?

**Solution:** The project is the editable source and configuration. The build creates an installable app package.

### Exercise 2: Handle denied location access

A weather app can show a forecast when the user enters a city. The user denies location access. What should the app do?

**Solution:** Do not crash or block the whole app. Let the user enter a city manually, and explain that automatic nearby forecasts need location access if the user tries that feature again.

### Exercise 3: Select background work

A news app wants to refresh headlines occasionally, even when closed. Should it run a permanent busy loop?

**Solution:** No. A permanent busy loop wastes battery. Use an appropriate scheduled background-work mechanism and accept that periodic work may not run at an exact second.

### Exercise 4: Adapt a tablet layout

A recipe screen shows ingredients and cooking steps. What useful layout could a tablet use?

**Solution:** Show ingredients in one pane and the selected recipe steps in another pane. On a narrow phone, show one pane at a time or stack them vertically.

## Coding challenge: Permission-aware nearby weather

### Task

Write pseudocode for a weather screen that can use nearby weather when location is available, but still works with a manually entered city. Include the permission-denied path.

### Solved answer

```text
show weather screen
if user has entered a city:
    load forecast for that city
else if location permission is granted:
    request an available location
    if a location is returned:
        load forecast for that location
    else:
        ask user to enter a city
else:
    show a city input and explain the optional nearby feature

when user submits a city:
    validate the city input
    load forecast for that city
```

The design does not make location permission mandatory. It checks results and provides a useful manual path.

## Chapter recap

- Android provides APIs and services between apps and device hardware.
- Source projects, installable packages, application IDs, and running processes are different things.
- Platform versions and device types affect compatibility and interface design.
- Permission decisions can change, so apps must handle denied access.
- Background work should match the user's task and respect battery limits.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
