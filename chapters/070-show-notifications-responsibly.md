# Chapter 070 - Show Notifications Responsibly

A notification can inform a person when the app is not on screen. Use notifications for useful, timely events and respect user choice. Android versions differ in permission and delivery behavior, so declare and request access according to the app's target platform.

## Create a notification channel

On Android versions that use channels, notifications must belong to a channel. Create it once, usually during app startup:

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    val channel = NotificationChannel(
        "study_reminders",
        "Study reminders",
        NotificationManager.IMPORTANCE_DEFAULT
    ).apply {
        description = "Reminders selected by the learner"
    }
    getSystemService(NotificationManager::class.java)
        .createNotificationChannel(channel)
}
```

People can change a channel's behavior in system settings. Do not repeatedly recreate channels with changed importance and expect to override their choices.

## Build a notification

```kotlin
val notification = NotificationCompat.Builder(context, "study_reminders")
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("Time for a short review")
    .setContentText("Continue your Kotlin lesson when you are ready.")
    .setPriority(NotificationCompat.PRIORITY_DEFAULT)
    .setAutoCancel(true)
    .build()

NotificationManagerCompat.from(context).notify(1001, notification)
```

Use a valid monochrome small icon. Request notification permission where required and handle denial gracefully. The feature should still work in the app if notifications are declined.

## Make actions safe

A notification tap usually opens a relevant screen through a `PendingIntent`. Use an explicit intent and immutable pending intent where possible:

```kotlin
val intent = Intent(context, MainActivity::class.java)
    .putExtra("lessonId", lessonId)

val pendingIntent = PendingIntent.getActivity(
    context,
    lessonId,
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)
```

Validate incoming extras as untrusted input. Do not put secrets in notification text or intent extras that could be exposed.

## Privacy and timing

- Show only information appropriate for the lock screen.
- Use generic text for sensitive events and let the user open the app to see details.
- Avoid noisy reminders and provide a way to control or disable them.
- Group repeated notifications and update an existing notification ID when appropriate.
- Schedule reminders using a suitable API and respect battery and user settings.

## Questions with answers

1. **What is a notification channel for?** It groups notifications so people can control their behavior.
2. **Can an app force a person to re-enable a disabled channel?** No. Respect system and user settings.
3. **Why use an explicit intent for notification navigation?** It clearly identifies the destination and avoids ambiguous routing.
4. **What should happen if notification permission is denied?** The core app should remain usable and the feature can offer in-app alternatives.
5. **What kind of content belongs on a lock screen?** Only content safe for anyone who might see the device, unless the user has chosen a more private system setting.

## Solved exercises

1. **A learning reminder should be user-controlled.** Put it in a dedicated channel and provide app settings to turn reminders off.
2. **The app posts duplicate reminders each refresh.** Reuse a stable notification ID or group notifications.
3. **A private account alert includes full personal details.** Replace it with a generic message and show details after the user opens the app.
4. **Permission is denied.** Keep the lesson accessible and do not repeatedly prompt without context.

## Solved coding challenge: lesson reminder

```kotlin
fun postLessonReminder(context: Context, lessonId: Int) {
    val openLesson = Intent(context, MainActivity::class.java)
        .putExtra("lessonId", lessonId)
    val tapAction = PendingIntent.getActivity(
        context,
        lessonId,
        openLesson,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )

    val notification = NotificationCompat.Builder(context, "study_reminders")
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle("Your lesson is ready")
        .setContentText("Open the app to continue learning.")
        .setContentIntent(tapAction)
        .setAutoCancel(true)
        .build()

    NotificationManagerCompat.from(context).notify(lessonId, notification)
}
```

Before calling this function, ensure the channel exists and that the app has notification access where required. The destination should validate `lessonId` before loading data.

## Chapter recap

Create channels, request permission appropriately, use safe tap actions, and write privacy-conscious notification text. Make notifications useful and easy for people to control.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
