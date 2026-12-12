# Chapter 129 - Verify and Test Android App Links

Deep links let an app open a particular destination from a URI. Android App Links add domain verification so supported web links can open the associated app directly. A link is still untrusted input: verification helps choose the app, but it does not validate every path, query parameter, or requested action.

## Declare a narrow link filter

Add an intent filter for the expected action, categories, scheme, and host. Use `android:autoVerify="true"` for eligible HTTPS App Links and declare only the hosts the app owns. Broad wildcard paths can unintentionally route unrelated pages into the app.

```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data
        android:scheme="https"
        android:host="links.example.com"
        android:pathPrefix="/items/" />
</intent-filter>
```

The domain must publish the platform association file that names the app package and signing certificate. Debug and release signing certificates may differ, so verification should be tested with the intended build configuration.

## Parse and validate destinations

Parse the incoming URI and map only known paths to internal destinations. Validate identifier format, query parameters, account state, and authorization. An incoming URL should never directly grant access to private content or trigger a destructive action without confirmation.

```kotlin
sealed interface LinkDestination {
    data class Item(val id: String) : LinkDestination
    data object Home : LinkDestination
}

fun destinationFrom(uri: Uri): LinkDestination {
    if (uri.scheme != "https" || uri.host != "links.example.com") {
        return LinkDestination.Home
    }
    val segments = uri.pathSegments
    if (segments.size == 2 && segments[0] == "items") {
        val id = segments[1]
        if (id.matches(Regex("[A-Za-z0-9_-]{1,40}"))) {
            return LinkDestination.Item(id)
        }
    }
    return LinkDestination.Home
}
```

After parsing, the app must still check that the signed-in user may view the item. If the user is signed out, preserve the destination safely through sign-in and recheck authorization afterward.

## Verify and test links

Test on a device or emulator with the actual application ID and signing certificate. Check verification state with the Android link-handling tools for the supported platform version. Open valid and invalid links, links with extra query parameters, encoded path segments, unknown IDs, and links when the app is not installed.

Verify these user paths:

- Verified HTTPS link opens the expected app destination.
- A non-owned host or unsupported scheme does not route to a protected screen.
- An unknown path falls back to a safe screen or the browser.
- A signed-out user can sign in and then receives a fresh authorization check.
- Back navigation returns to a sensible place.

## Keep routing predictable

Use one central route parser rather than duplicating URI parsing across Activities. Keep browser fallback pages useful. Avoid including secrets in link query parameters because URLs can be logged, copied, or shared.

## Questions with answers

1. **What distinguishes an Android App Link from a generic deep link?** App Links use verified association between an HTTPS domain and the app.
2. **Does domain verification make every URL parameter safe?** No. The app must validate path, query, identifiers, account state, and authorization.
3. **Why test with the release signing certificate?** The published domain association must match the certificate used by the installed build.
4. **Should a link contain an access token in its query string?** No. URLs may be copied or recorded. Use a secure sign-in or authorization flow instead.
5. **What should happen for an unknown path?** Route to a safe fallback or leave the link to the browser, not an arbitrary protected screen.

## Solved exercises

1. **A filter accepts every path on a domain, and the app opens `/admin` from a public link.** Narrow the intent filter and map only explicitly supported paths.
2. **A link's item ID is passed directly into a database query without validation.** Validate its format, use parameterized queries, and verify the signed-in user has access.
3. **Testing works in debug but fails after release.** Check that the association file includes the release package and signing certificate, then verify the actual release build.
4. **A link opens private data after the account changed.** Recheck authentication and authorization on every route and clear stale account-scoped state.

## Solved coding challenge: normalize a link route

Return a canonical route for a known item path and reject all other hosts and paths.

```kotlin
fun canonicalItemRoute(uri: Uri): String? {
    if (uri.scheme != "https" || uri.host != "links.example.com") return null
    val parts = uri.pathSegments
    if (parts.size != 2 || parts[0] != "items") return null
    val id = parts[1]
    if (!id.matches(Regex("[A-Za-z0-9_-]{1,40}"))) return null
    return "items/$id"
}
```

Ignore unrecognized query parameters unless the feature explicitly defines them. The canonical result is a route request, not proof that the caller can access the item.

## Chapter recap

Verified App Links associate HTTPS domains with an app, but input validation and authorization remain the app's responsibility. Declare narrow filters, verify signing configuration, test edge cases, and use a safe fallback.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
