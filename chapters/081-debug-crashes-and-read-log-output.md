# Chapter 081 - Debug Crashes and Read Log Output

Debugging is the process of finding the cause of unexpected behavior. A crash stack trace usually shows the exception, message, and call path that led to the failure.

## Read a stack trace from the top

Start with the exception type and message, then locate the first stack frame that belongs to your code. Framework frames show how execution reached that point. The line number in your source file is often the best starting place.

Common examples:

- `NullPointerException`: code used a value that was unexpectedly null.
- `IndexOutOfBoundsException`: code accessed a list or array position outside its valid range.
- `IllegalStateException`: an operation happened in a state where it was not allowed.
- `IOException`: file or network input/output failed.

Do not fix a crash by catching every exception and ignoring it. Find the violated assumption and make the behavior safe.

## Use logs purposefully

```kotlin
private const val TAG = "LessonRepository"

try {
    val lessons = api.getLessons()
    Log.d(TAG, "Loaded ${lessons.size} lessons")
} catch (e: IOException) {
    Log.w(TAG, "Lesson request failed", e)
}
```

Use log levels consistently: debug for development detail, info for useful milestones, warning for recoverable problems, and error for failures that need attention. Avoid logging personal data, credentials, or complete response bodies.

## Debugger workflow

1. Reproduce the problem with clear steps.
2. Read the exception and identify the first app-owned frame.
3. Set a breakpoint and inspect relevant values.
4. Follow the call path and check assumptions.
5. Fix the root cause and add a regression test.
6. Re-run the failing path and nearby tests.

A breakpoint pauses execution so you can inspect variables and step through code. Conditional breakpoints can help when the issue occurs only for a particular record.

## Handle errors at the right boundary

Catch expected failures at a boundary that can respond meaningfully, such as a repository translating an I/O failure or a ViewModel displaying a UI error. Do not catch errors at a low level merely to return a fake successful value.

## Questions with answers

1. **Which stack trace frame should you inspect first?** The first frame in your own code near the failure.
2. **Should tokens be printed to logs for debugging?** No. Redact sensitive values.
3. **Why add a regression test after fixing a crash?** It protects the behavior from breaking again.
4. **Should an empty catch block hide an exception?** No. Handle expected failures or let unexpected programming errors surface.
5. **What is a breakpoint for?** Pausing execution to inspect state and control flow.

## Solved exercises

1. **Crash says index 5 but a list has 5 items. What is wrong?** Valid indexes are 0 through 4, so index 5 is out of range.
2. **Stack trace shows your mapper after JSON parsing. Where do you start?** Inspect the mapper's assumptions and the data value at the first app-owned frame.
3. **A log contains a bearer token.** Remove it, redact it, and rotate the exposed credential if it was shared.
4. **A crash is intermittent.** Capture reproducible inputs, add targeted logging without private data, or use a conditional breakpoint.

## Solved coding challenge: safe list access

```kotlin
fun lessonTitle(items: List<Lesson>, index: Int): String {
    return items.getOrNull(index)?.title ?: "Lesson unavailable"
}
```

This avoids an out-of-bounds exception and gives the caller a deliberate fallback. If an invalid index indicates a programming bug rather than normal input, report it appropriately in debug builds and correct the caller too.

## Chapter recap

Use the exception and first app-owned stack frame to find a root cause. Add purposeful safe logs, inspect state with breakpoints, handle expected failures at useful boundaries, and protect private data.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
