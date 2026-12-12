# Chapter 116 - Send Push Notifications with Firebase Cloud Messaging

Push messaging lets a trusted server notify an installed app about an event. Android may deliver messages while the app is active or backgrounded, subject to system limits and notification settings. Do not treat push delivery as guaranteed or use a message as the only copy of important data.

## Message types

A notification message is intended to be displayed to the user. A data message carries app-defined key-value data for the app to process. Delivery and callback behavior can differ based on app state and message priority, so design and test both foreground and background paths.

Keep payloads small. Send an identifier and fetch current details from the server rather than placing sensitive records in the notification payload.

## Handle token changes

The app receives a registration token that identifies an installation. Send it to your backend over a secure authenticated channel, associate it with the signed-in account, and update it when it changes. Remove or disassociate it on sign-out. Never treat the token as a user identity or authorization credential.

## Process data messages safely

```kotlin
class StudyMessagingService : FirebaseMessagingService() {
    override fun onNewToken(token: String) {
        applicationScope.launch {
            tokenRepository.uploadCurrentInstallationToken(token)
        }
    }

    override fun onMessageReceived(message: RemoteMessage) {
        val lessonId = message.data["lessonId"]?.toLongOrNull() ?: return
        notificationRepository.showLessonReminder(lessonId)
    }
}
```

A real app should use appropriate dependency injection and process-lifetime work. Keep message handling short. Schedule durable work for longer operations, and validate payloads as untrusted input.

## Backend responsibilities

The server should send messages only to authorized installation tokens and avoid including confidential data. Remove invalid tokens when the messaging service reports that they are no longer registered. Protect server credentials and never place them in the Android client.

## Notification permissions and channels

A push message does not bypass Android notification permission or channel settings. Create the appropriate channel, handle denied permission, and make in-app content available even if a notification cannot be shown.

## Questions with answers

1. **Is push message delivery guaranteed?** No. Delivery can be delayed, collapsed, or unavailable.
2. **Should confidential data be placed in the message payload?** Prefer sending a minimal identifier and fetching protected data after normal authentication.
3. **What is a registration token?** An installation address used by the messaging service, not proof of the user's identity.
4. **What should happen when the token changes?** Update the backend's installation record and associate it with the correct signed-in account.
5. **Can push notifications ignore a disabled channel?** No. Respect system permission and user channel settings.

## Solved exercises

1. **A push contains a full private account balance.** Replace it with a generic alert and fetch details after authentication.
2. **The user signs out but the backend keeps the installation tied to that account.** Disassociate the token or update its account mapping during sign-out.
3. **A background message requires a long database reconciliation.** Enqueue durable work rather than blocking message handling.
4. **A token is copied into app source code.** Remove it and rotate server credentials; client code must not contain privileged messaging credentials.

## Solved coding challenge: route a reminder safely

```kotlin
fun handleReminder(data: Map<String, String>) {
    val lessonId = data["lessonId"]?.toLongOrNull()?.takeIf { it > 0 } ?: return
    val title = data["title"]?.take(80)?.takeIf { it.isNotBlank() } ?: "A lesson is ready"
    notificationRepository.show(title = title, lessonId = lessonId)
}
```

The handler validates the identifier, limits untrusted title length, and routes only the minimum necessary data. The screen opened by the notification must still load the lesson through normal repository and authorization checks.

## Chapter recap

Push messages are hints that prompt an app to refresh or notify. Keep payloads minimal, manage installation tokens securely, handle background limits, and respect notification permissions and user settings.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
