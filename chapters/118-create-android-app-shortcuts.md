# Chapter 118 - Create Android App Shortcuts

An app shortcut lets a person jump from an app icon to a useful destination or action. Long-pressing an app icon can show shortcuts such as “New note” or “Open downloads.” A shortcut saves navigation steps, but it should lead to a clear, supported task.

## Shortcut types

- **Static shortcuts** are declared in app resources. They are available after installation and are suitable for stable destinations.
- **Dynamic shortcuts** are published by the app while it runs. They can reflect recent or common actions.
- **Pinned shortcuts** are added to the launcher at the user's request. The app asks the launcher to pin them and must not assume the request was accepted.

Use the AndroidX Shortcut Manager compatibility API when the app needs consistent behavior across supported Android versions. Keep shortcut IDs stable so you can update or remove the intended shortcut later.

## Choose useful destinations

A good shortcut opens a specific screen or starts a small, understandable task. For example, a notes app could offer “New note” and “Search notes.” Avoid shortcuts that expose private data, trigger an irreversible action immediately, or duplicate the same destination with confusing names.

Shortcut labels should be short. Icons should be simple and recognizable. If a shortcut depends on a signed-in account, handle signed-out state and account changes safely.

## Publish a dynamic shortcut

The following example uses AndroidX's `ShortcutManagerCompat`. Add the AndroidX Core dependency to the app before using these classes.

```kotlin
fun publishNewNoteShortcut(context: Context) {
    val openIntent = Intent(context, MainActivity::class.java).apply {
        action = Intent.ACTION_VIEW
        putExtra("destination", "new-note")
    }

    val shortcut = ShortcutInfoCompat.Builder(context, "new-note")
        .setShortLabel("New note")
        .setLongLabel("Create a new note")
        .setIcon(IconCompat.createWithResource(context, R.drawable.ic_note))
        .setIntent(openIntent)
        .build()

    ShortcutManagerCompat.pushDynamicShortcut(context, shortcut)
}
```

The Activity must check the destination extra and navigate through the app's normal navigation system. Do not trust shortcut extras as authorization. Check the user's current account and permissions before showing protected content.

## Keep shortcuts in sync

Dynamic shortcuts can become stale when app state changes. Update or remove shortcuts when their destinations no longer make sense, such as after a user signs out or deletes a workspace. Do not publish a large list of every item the user has ever opened. Keep the list focused on recent or frequent destinations.

```kotlin
fun removePrivateShortcuts(context: Context) {
    ShortcutManagerCompat.removeDynamicShortcuts(
        context,
        listOf("recent-private-item", "account-dashboard")
    )
}
```

When possible, use generic labels that do not reveal private information on a launcher that may be visible to other people.

## Request a pinned shortcut

Pinned shortcuts are user controlled. Check whether the launcher supports pinning, request the pin, and treat the result as optional. The app should continue to work if the launcher declines or does not support the request.

```kotlin
fun requestPinnedSearchShortcut(context: Context) {
    if (!ShortcutManagerCompat.isRequestPinShortcutSupported(context)) return

    val intent = Intent(context, MainActivity::class.java).apply {
        action = Intent.ACTION_VIEW
        putExtra("destination", "search")
    }

    val shortcut = ShortcutInfoCompat.Builder(context, "pinned-search")
        .setShortLabel("Search")
        .setIntent(intent)
        .build()

    ShortcutManagerCompat.requestPinShortcut(context, shortcut, null)
}
```

## Test shortcuts

Test each shortcut from the launcher on supported Android versions and launcher apps. Verify the destination, back behavior, signed-out state, and behavior when the shortcut's data has been removed. Test that labels and icons remain understandable and that sensitive data is not exposed.

## Questions with answers

1. **When should a shortcut be static?** When its destination is stable and useful for most users.
2. **When should a shortcut be dynamic?** When the app should publish or update a small set of useful destinations based on current app state.
3. **Does requesting a pinned shortcut guarantee it appears?** No. The launcher and user control whether it is pinned.
4. **Should an intent extra grant access to private data?** No. Extras indicate a requested destination, but the app must still check authentication and authorization.
5. **Why remove shortcuts on sign-out?** To avoid stale destinations and reduce the chance of revealing account-specific information.

## Solved exercises

1. **A shopping app offers a shortcut called “Buy saved item” that instantly places an order. What should change?** Use a shortcut such as “Saved items” that opens a review screen. Require the normal confirmation before purchase.
2. **A dynamic shortcut points to a document that was deleted. What should the app do?** Remove or update the shortcut when the document is deleted. If opened anyway, show a helpful fallback instead of crashing.
3. **The app assumes every launcher supports pinning. What is the fix?** Check support first, make the request optional, and keep the in-app destination available.
4. **A shortcut label contains a customer's full name. What is a safer label?** Use a general label such as “Recent document” so launcher previews reveal less private information.

## Solved coding challenge: route a shortcut safely

Read a destination extra, allow only known destinations, and fall back to the home screen for anything else.

```kotlin
fun destinationFromShortcut(intent: Intent): String {
    return when (intent.getStringExtra("destination")) {
        "new-note" -> "new-note"
        "search" -> "search"
        else -> "home"
    }
}
```

Use the returned value to request navigation. Before displaying account data, verify the user's current signed-in state and access rights. This allowlist prevents arbitrary extra values from becoming navigation commands.

## Chapter recap

Shortcuts provide fast entry points from the launcher. Choose focused destinations, distinguish static, dynamic, and pinned shortcuts, keep dynamic entries current, protect private information, and validate all shortcut input before navigating.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
