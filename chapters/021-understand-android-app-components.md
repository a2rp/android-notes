# Chapter 021 - Understand Android App Components

## What is an app component?

Android components are entry points through which the operating system or another app can interact with an application. Each component has a distinct responsibility and lifecycle. A component is not the same thing as a screen widget or a Kotlin class chosen only for code organization.

The four foundational component types are Activity, Service, BroadcastReceiver, and ContentProvider. Most beginner apps will work with Activities first and may use the other types only when a feature requires them.

## Activity: user interaction

An Activity provides a window for user interaction. It can host a Compose UI or an older View-based interface. A single-activity app can host many destinations and screens inside one Activity.

Example responsibilities:

- display a home screen;
- collect a search query;
- show a selected item's details;
- coordinate navigation between app destinations.

A composable is not an Activity. A composable describes UI content, while an Activity is an Android component managed by the platform.

## Service: work without a visible screen

A Service can represent work that is not directly tied to a visible Activity. Examples include media playback or a connection that must remain active for a user-visible task. Services are subject to current background execution rules, and starting one does not guarantee unlimited background runtime.

Do not create a Service for every background operation. Work that can be deferred or scheduled may fit a dedicated background-work API better. For media or other ongoing user-visible work, use the platform pattern designed for that use case.

## BroadcastReceiver: respond to a broadcast

A BroadcastReceiver receives a broadcast event and reacts briefly. It can be registered in the manifest for supported events or registered dynamically while code is active, depending on the event and platform requirements.

Receiver work should be quick. If substantial work is needed, hand it to an appropriate scheduled or asynchronous mechanism. Do not assume a receiver is a permanent background process.

## ContentProvider: structured data boundary

A ContentProvider offers structured data through a defined interface, often identified by a content URI. It can allow controlled data sharing between apps or expose data to system features. An app that only reads and writes its own local database may not need a provider.

Sharing data requires careful permission and access design. Expose only the data intended for other callers.

## Component declarations and intents

Components that Android must discover are declared in the manifest. An Intent can request an action, such as opening an Activity. Explicit intents identify a specific component. Implicit intents describe an action and data so Android can find a compatible handler.

Example explicit navigation:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)
intent.putExtra("item_id", 42)
startActivity(intent)
```

This code assumes an Activity context and a declared `DetailsActivity`. In modern single-activity apps, navigation within the app may be handled by a navigation library instead of launching another Activity for every screen.

## Match the component to a feature

| Feature | Typical component or approach |
|---|---|
| Show a screen | Activity hosting UI |
| Play ongoing audio | Media playback service pattern |
| React to a supported broadcast | BroadcastReceiver with minimal work |
| Share structured records with another app | ContentProvider, when cross-app sharing is needed |
| Refresh data later | Scheduled background work, when deferral is acceptable |

Choose the smallest appropriate mechanism. A component adds lifecycle and security responsibilities.

## Component lifecycle and ownership

Android controls component creation and destruction. An Activity can be recreated; a receiver may only live for a short callback; a Service may be stopped by the system or app. Do not store the only copy of important app data in a component instance. Put durable data in an appropriate repository and persistent store.

## Security basics

- Do not export a component unless another app needs to access it.
- If an exported component accepts input, validate it as untrusted.
- Protect shared data with suitable permissions.
- Avoid placing private data in Intent extras that might cross trust boundaries.
- Keep component responsibilities narrow and document why external access is needed.

## Questions with solved answers

### 1. Is a Compose function an Android component?

No. It describes UI content. An Activity is a platform-managed component that can host that UI.

### 2. Should a Service be used for a task that can run later when convenient?

Usually no. A scheduled background-work API may fit deferred work better. A Service is for cases that require its specific lifecycle and behavior.

### 3. What should a BroadcastReceiver do?

It should respond quickly to an event and hand off longer work to an appropriate mechanism.

### 4. When might an app need a ContentProvider?

When it intentionally exposes structured data through a controlled interface, often for sharing with other apps.

### 5. What does exported mean for a component?

It indicates that other apps may be able to launch or interact with that component, subject to platform rules and permissions.

## Exercises with solutions

### Exercise 1: Choose a component for a screen

A user opens an account settings page. What component hosts the user interaction?

**Solution:** An Activity can host the UI. In a single-activity design, the settings page may be one destination inside the app's main Activity.

### Exercise 2: Choose a component for audio

A user starts a playlist and locks the screen while audio continues. What general platform pattern should be investigated?

**Solution:** The media playback service pattern, following current platform requirements for ongoing user-visible playback.

### Exercise 3: Bound receiver work

A receiver gets an event and needs to upload a large file. Should it perform the full upload synchronously in its callback?

**Solution:** No. The callback should finish quickly and delegate the upload to a suitable managed work mechanism.

### Exercise 4: Reduce exposure

An internal-only Activity is accidentally exported. What is the risk?

**Solution:** Other apps may be able to invoke it. Make it non-exported unless external access is required, and validate any data received by components that are exposed.

## Coding challenge: Route a reminder action

### Task

Design a reminder notification action that opens a specific task screen. State the component, the data to pass, and two safety checks.

### Solved answer

- The Activity hosts the task screen. A notification action can carry an Intent that targets the app's entry Activity and includes the task identifier.
- Read the identifier from the Intent and verify it refers to a task the signed-in user may access.
- Avoid passing sensitive task content in the Intent. Load authorized data from the app's repository.
- Ensure the receiving component's exported configuration matches whether external apps should open it.

Illustrative Kotlin extraction:

```kotlin
val taskId = intent.getIntExtra("task_id", -1)
if (taskId > 0) {
    viewModel.openTask(taskId)
} else {
    viewModel.showInvalidTaskMessage()
}
```

A positive ID check prevents a missing extra from being treated as a valid task. Authorization must still be enforced by the data layer.

## Chapter recap

- Activities host user interaction; composables describe UI inside them.
- Services support specific work that is not directly tied to a visible screen.
- Receivers respond briefly to broadcasts.
- Providers expose structured data through a controlled boundary.
- Component exposure and incoming data must be designed securely.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
