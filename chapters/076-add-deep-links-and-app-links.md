# Chapter 076 - Add Deep Links and App Links

A deep link opens a specific destination inside an app, such as a lesson detail screen. It may come from another app, a notification, or a shared message. Treat every incoming link as external, even if it looks like a link created by your own app.

## URI parts

A URI can include a scheme, host, path, and query parameters. For example, a lesson link may identify lesson ID 42. Parse the parts you need and reject malformed or unsupported values.

## Declare an intent filter

A manifest intent filter can route matching links to an Activity. App links use verified web domains so the operating system can associate a website with an installed app. Configure domain verification and the correct manifest attributes for the current Android version.

Do not add a broad filter that captures unrelated paths. Restrict the host and path patterns to the destinations the app supports.

## Parse and validate incoming data

```kotlin
fun lessonIdFrom(intent: Intent): Int? {
    val uri = intent.data ?: return null
    if (uri.scheme != "https") return null
    if (uri.host != "learn.example") return null
    if (uri.pathSegments.firstOrNull() != "lessons") return null
    return uri.pathSegments.getOrNull(1)?.toIntOrNull()?.takeIf { it > 0 }
}
```

A valid deep link should navigate to a screen, not grant access by itself. Load the record through normal repository authorization rules. A link containing another user's ID must not bypass access control.

## Navigation and back stack

Route a parsed link into the app's navigation system. Decide what the back button should do when the app was opened from outside. Avoid creating duplicate copies of the same destination when notification taps or repeated intents arrive.

## Handle invalid and missing content

- Missing ID: show a safe fallback destination.
- Malformed ID: reject it and avoid a crash.
- Valid format but unknown lesson: show a not-found state.
- Restricted resource: require normal sign-in and server authorization.

## Questions with answers

1. **What is a deep link?** A link that opens a specific app destination.
2. **Does a matching link prove the user may view the content?** No. Access controls still apply.
3. **Why validate scheme and host?** To reject links outside the intended format and avoid unexpected routing.
4. **What should happen for an unknown ID?** Show a not-found or safe fallback state.
5. **What makes an app link distinct from a custom deep link?** A verified website association can let the operating system route the site's links directly to the app.

## Solved exercises

1. **A link has `lessonId=abc`.** `toIntOrNull()` returns null; show a safe invalid-link route.
2. **A link uses an unexpected host.** Reject it or route to a safe browser/fallback behavior.
3. **A link points to a private document.** Require normal authentication and server-side authorization.
4. **Opening the same link twice creates duplicate screens.** Normalize the navigation event and use suitable single-top/back-stack behavior.

## Solved coding challenge: validate a lesson deep link

```kotlin
data class LessonLink(val id: Int)

fun parseLessonLink(uri: Uri?): LessonLink? {
    if (uri == null || uri.scheme != "https" || uri.host != "learn.example") return null
    val segments = uri.pathSegments
    if (segments.size != 2 || segments[0] != "lessons") return null
    val id = segments[1].toIntOrNull()?.takeIf { it > 0 } ?: return null
    return LessonLink(id)
}
```

For a valid result, navigate to a lesson destination and load it through the repository. A failed lookup should show a not-found state; never trust link parameters as proof of permission.

## Chapter recap

Deep links connect external entry points to app destinations. Restrict and validate routes, handle malformed or missing resources, manage the back stack, and enforce access control independently of the link.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
