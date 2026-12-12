# Chapter 132 - Add Privacy-safe Crash Reporting

Crash reporting helps a team find and fix failures that occur on real devices. Analytics can show whether a feature is used or where a flow is abandoned. Both can collect sensitive information, so begin with a clear purpose, collect the minimum useful data, and follow the app's privacy commitments.

## Separate crashes from product analytics

Crash reports describe failures such as an uncaught exception or application-not-responding event. Product analytics record defined events such as “lesson completed.” Keep the event model small and understandable. Do not record every tap simply because the SDK can collect it.

Use a maintained reporting library or service selected by the project. Initialize it according to the library's setup and platform requirements. The example below is intentionally a small interface so app code does not depend everywhere on one vendor.

```kotlin
interface Diagnostics {
    fun recordNonFatal(error: Throwable, context: Map<String, String> = emptyMap())
    fun recordEvent(name: String, attributes: Map<String, String> = emptyMap())
}

class LessonViewModel(private val diagnostics: Diagnostics) : ViewModel() {
    fun onLessonCompleted(lessonId: String) {
        diagnostics.recordEvent(
            name = "lesson_completed",
            attributes = mapOf("lesson_type" to "practice")
        )
    }
}
```

Avoid adding a raw user ID, email, document title, message contents, or access token to diagnostic attributes. If an identifier is necessary for support, use a documented, pseudonymous value and protect access to the data.

## Record useful, safe context

Useful diagnostic context includes app version, OS version, screen or feature name, operation category, and a non-sensitive error code. Prefer stable enums over free-form text. Before reporting an error, remove sensitive values from exception messages and breadcrumbs if they can contain user data.

For obfuscated release builds, upload the matching mapping file through the controlled release process so stack traces can be interpreted. Never include signing credentials or backend secrets in diagnostic metadata.

## Respect consent and data controls

Decide whether diagnostics start before or after consent according to the app's privacy design and applicable requirements. Provide a clear disclosure and a way to control optional analytics when required. Test that opt-out is respected after process restarts and across account changes.

Limit retention, access, and event detail to what the team needs. Use sampling for high-volume nonfatal events when appropriate. Review diagnostic fields when new features are added.

## Questions with answers

1. **What is a crash report useful for?** It helps diagnose failures, stack traces, device context, and reproducible patterns.
2. **Should analytics capture every text field value?** No. Text can contain personal data; collect only defined, necessary events.
3. **Why use stable error codes?** They support grouping and analysis without including sensitive free-form messages.
4. **What is needed to read an obfuscated release crash?** The matching R8 mapping file for that exact release.
5. **Why test opt-out after an app restart?** A control that resets after process recreation does not reliably honor the user's choice.

## Solved exercises

1. **A crash breadcrumb includes the full URL with a session token.** Strip query credentials and record only a safe route category or host if needed.
2. **An analytics event includes a user's email address to identify a funnel.** Replace it with an anonymous or appropriately pseudonymous identifier, or redesign the event to avoid identity entirely.
3. **The team receives thousands of duplicate nonfatal reports.** Group by stable error fingerprints, remove noisy expected conditions, and sample only where it preserves useful diagnosis.
4. **Opt-out changes only the visible setting but SDK collection continues.** Connect the preference to the SDK's collection controls and verify behavior across relaunch and sign-out.

## Solved coding challenge: redact sensitive diagnostic fields

Allow only a small set of explicitly safe keys and discard other attributes before reporting.

```kotlin
private val safeDiagnosticKeys = setOf("screen", "operation", "error_code")

fun safeAttributes(input: Map<String, String>): Map<String, String> =
    input.filterKeys { it in safeDiagnosticKeys }
```

This allowlist prevents accidental inclusion of fields such as `email`, `token`, or `message`. Review allowed values too, because a value can still contain sensitive text even under a safe key.

## Chapter recap

Diagnostics help improve reliability when they are focused and privacy-aware. Separate crash reporting from analytics, use safe structured context, retain mapping files for releases, and verify consent and opt-out behavior.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
