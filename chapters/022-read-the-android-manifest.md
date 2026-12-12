# Chapter 022 - Read the Android Manifest

## What the manifest tells Android

The manifest is an XML file that describes essential information about an Android app. Android and build tools use it to understand the app identity, declared components, capabilities, and other configuration.

A manifest is not a place to put screen layout or general Kotlin logic. It describes the app to the platform.

## Application and Activity declaration

A simplified manifest could look like this:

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

The `application` element contains app-level configuration. The Activity declares a screen component. The launcher intent filter tells Android that this Activity is an entry point when the user taps the app icon. A launchable component with an intent filter must have an appropriate exported value under current platform requirements.

Real templates commonly use string resources and generated configuration instead of hard-coded labels. Treat this as a simplified example to understand structure.

## Declaring components

Activities, services, receivers, and providers that Android needs to discover are represented in the manifest or registered through supported runtime APIs.

An Activity entry may include its class name and whether it can be started from outside the app. Export only components that truly need external access. When an external app can invoke a component, validate all incoming values.

## Permissions

Permissions declare that an app may need access to a protected capability. The app then follows the runtime request flow when a permission requires user approval.

A declaration can look like:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

Do not add permissions preemptively. Add a permission only when a real feature needs it. Explain the feature, request access at the appropriate time, check the result, and handle denial. Some capabilities have alternatives that avoid broad access, such as letting a user select one file or photo.

## Intent filters

An intent filter advertises actions or data patterns a component can handle. The launcher filter is one example. A filter may also support opening a supported content type or an app link.

An intent filter is not an access-control mechanism. If a component is reachable from outside, treat input as untrusted and validate it even if the filter appears specific.

## App label and resources

Use a string resource for a user-facing app name:

```xml
<application android:label="@string/app_name">
```

Then define it in a resource file:

```xml
<resources>
    <string name="app_name">Study Tracker</string>
</resources>
```

This makes the text easier to translate and maintain. Projects may use theme and icon attributes as well.

## Manifest merging

An Android project may include libraries or build variants whose manifest entries are merged during the build. The final manifest can therefore contain declarations that are not all visible in the app's source manifest. If a permission or component unexpectedly appears, inspect the merged manifest view and identify which dependency or source contributed it before changing configuration.

## Common mistakes

- Declaring a component in source but forgetting that platform discovery requires registration.
- Exporting an internal component without need.
- Adding a permission without a feature or user explanation.
- Assuming an intent filter validates callers.
- Hard-coding user-visible text instead of using a resource.
- Editing a merged or generated manifest output rather than the source configuration.

## Questions with solved answers

### 1. What is the manifest's main role?

It describes app information and platform-discoverable components and capabilities.

### 2. Does the manifest contain the visual layout of a Compose screen?

No. UI is described in Compose or layout resources. The manifest describes the app to Android.

### 3. Does an intent filter make an exported Activity private?

No. A filter describes what the component can handle. Export configuration and permissions control external access.

### 4. Should every app request location permission at installation?

No. An app should declare and request only the access required by a real feature.

### 5. What is manifest merging?

Build tools combine manifest declarations from the app, its libraries, and variants into a final manifest.

## Exercises with solutions

### Exercise 1: Find the launcher entry

Which manifest details make an Activity a typical app launcher entry?

**Solution:** An intent filter with the main action and launcher category, plus the required exported configuration for the target platform.

### Exercise 2: Remove an unnecessary permission

A text-only reading app declares camera permission but has no camera feature. What should happen?

**Solution:** Remove the unused permission from the source manifest or dependency configuration responsible for it. Do not ask users for access the app does not use.

### Exercise 3: Check an external link intent

A manifest filter accepts a link containing a task ID. Is it safe to trust that ID?

**Solution:** No. The app must validate the ID and verify access in its data layer because incoming intent data is untrusted.

### Exercise 4: Find a dependency permission

A permission appears in the merged manifest but not the app manifest. What should you inspect?

**Solution:** Inspect the merged manifest source information and dependency manifests to find which library or build variant contributed it.

## Coding challenge: Review a component declaration

### Task

A private internal screen is only navigated to within the app. It is declared as exported and receives an `account_id` extra. Propose a safer configuration and validation approach.

### Solved answer

- Set the Activity to non-exported unless an external caller is a documented requirement.
- Keep in-app navigation working through an explicit internal route or Intent.
- Parse the `account_id` with an invalid default, reject missing or malformed IDs, and check that the current user is authorized to view the account.
- Load account data from the repository instead of trusting sensitive details supplied in the Intent.

Illustrative validation:

```kotlin
val accountId = intent.getLongExtra("account_id", -1L)
if (accountId <= 0L) {
    showInvalidAccount()
} else {
    viewModel.loadAuthorizedAccount(accountId)
}
```

The positive-ID check handles malformed input, while authorization remains a separate required check.

## Chapter recap

- The manifest describes app metadata, components, and capabilities.
- Launcher filters identify entry points, but do not validate callers.
- Export only components that need external access.
- Request permissions only for real features and handle user denial.
- Inspect merged manifest output when declarations come from libraries or variants.

## References

- [Android Developers documentation](https://developer.android.com/guide); [Android app manifest guide](https://developer.android.com/guide/topics/manifest/)
