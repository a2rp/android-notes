# Chapter 071 - Use Broadcast Receivers Safely

A broadcast is a message that Android or an app sends to announce an event. A `BroadcastReceiver` handles a matching message for a short time. Receivers should respond quickly and delegate longer work to an appropriate API.

## A receiver example

```kotlin
class ReminderReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == "com.example.study.REMINDER") {
            // Post a short reminder or enqueue appropriate work.
        }
    }
}
```

An `onReceive` callback runs on the main thread and has a limited execution window. Do not perform a network request or lengthy database task directly inside it.

## Register a receiver

A receiver can be registered in the manifest for appropriate app-level events, or dynamically while a component is active. Choose the scope that matches the use case.

```kotlin
val receiver = ReminderReceiver()
val filter = IntentFilter("com.example.study.REMINDER")
ContextCompat.registerReceiver(
    context,
    receiver,
    filter,
    ContextCompat.RECEIVER_NOT_EXPORTED
)
```

Unregister dynamically registered receivers when their owner is done, such as in the corresponding lifecycle cleanup. If receiving an external broadcast is required, select export behavior carefully and validate the sender and data.

## Exported and not exported

An exported receiver can be reached by other apps and must treat incoming intents as untrusted. A not-exported receiver is limited to the app and system contexts allowed by the platform. Manifest components must declare export behavior where required by the targeted Android version.

Use explicit broadcasts for app-internal messages when possible. Avoid sending private data in a broadcast because other components might observe it if it is exported or otherwise accessible.

## Keep receiver work short

For brief work, update lightweight state or post a notification. For longer work, enqueue WorkManager or start a suitable foreground task when its rules apply. If using `goAsync()`, always call `finish()` and still complete work promptly; it does not grant unlimited background execution.

## Questions with answers

1. **What is a broadcast?** A message announcing an event to matching receivers.
2. **Should lengthy network work run in `onReceive`?** No. Delegate it to a suitable background mechanism.
3. **What does an exported receiver imply?** Other apps may be able to send it messages, so validate the input and protect sensitive actions.
4. **When should a dynamic receiver be unregistered?** When its owning component or feature no longer needs to receive events.
5. **Is `goAsync()` a way to run forever?** No. It only allows completion to continue briefly and still requires timely `finish()`.

## Solved exercises

1. **An app-only reminder action needs a receiver.** Register it as not exported where possible and use a specific action.
2. **A receiver needs to sync a large set of records.** Enqueue unique WorkManager work and return promptly.
3. **An exported receiver accepts a `userId` extra.** Validate the value and verify authorization before taking action; do not trust the sender's claimed identity.
4. **A receiver is dynamically registered from a screen.** Unregister it when the screen's active lifecycle ends.

## Solved coding challenge: enqueue safe short action

```kotlin
class SyncRequestReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != "com.example.study.SYNC") return

        val request = OneTimeWorkRequestBuilder<SyncWorker>().build()
        WorkManager.getInstance(context).enqueueUniqueWork(
            "study-sync",
            ExistingWorkPolicy.KEEP,
            request
        )
    }
}
```

The receiver validates its action and schedules durable work instead of running the sync itself. In a real app, make the action internal or protect it with the appropriate component and permission design.

## Chapter recap

Broadcast receivers handle short event callbacks. Choose export rules deliberately, validate incoming data, unregister dynamic receivers, and delegate longer work to WorkManager or another suitable component.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
