# Chapter 027 - Use Intents and Share Data Between Screens

## What is an Intent?

An Intent is a message describing an action an Android component should perform. It can ask Android to open a particular component, or describe a general action and allow Android to find a compatible app.

- An **explicit Intent** names a specific component, usually for navigation within your app.
- An **implicit Intent** describes an action such as viewing or sharing content, and Android can show an appropriate handler.

## Explicit navigation

A traditional multi-Activity app may open a details Activity like this:

```kotlin
val intent = Intent(this, LessonDetailsActivity::class.java)
intent.putExtra("lesson_id", lesson.id)
startActivity(intent)
```

The receiving Activity reads the value:

```kotlin
val lessonId = intent.getIntExtra("lesson_id", -1)
if (lessonId > 0) {
    viewModel.loadLesson(lessonId)
} else {
    viewModel.showInvalidLesson()
}
```

The default `-1` marks a missing value. Validate input before using it. For a single-Activity app, navigation may use a navigation library and route arguments instead of opening another Activity for each screen.

## Pass identifiers, not large objects

Pass a small stable identifier such as a lesson ID. Load the full data from a repository. Large objects can exceed platform transaction limits, become stale, or expose data unnecessarily.

Good pattern:

```text
Intent contains lesson ID -> destination validates ID -> repository loads lesson
```

Do not assume the destination can trust an ID. Verify that the current user may access the requested record.

## Implicit actions

An implicit Intent can ask another app to handle a common action. For example, share plain text:

```kotlin
val sendIntent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "I finished today's lesson")
}
startActivity(Intent.createChooser(sendIntent, "Share update"))
```

A chooser lets the user select a compatible app. Share only data the user expects to share.

## Open a web address

An app can request that Android open a web address in a browser:

```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://example.test/guide"))
startActivity(intent)
```

For user-provided or untrusted strings, parse and validate scheme and host rather than opening arbitrary input. The example address is illustrative.

## Activity results

When a screen needs a result from another component, use the modern activity result APIs in a real project instead of relying on deprecated patterns. Define a contract, launch it, and handle its result with lifecycle-aware registration. For simple in-app navigation, a shared state holder or navigation result mechanism may be more appropriate.

## Avoid leaking sensitive information

Intent extras may cross component boundaries. Do not put passwords, authentication tokens, or unnecessarily sensitive content into an Intent. Use a secure data flow and share only what is needed.

## Questions with solved answers

### 1. What does an explicit Intent identify?

It identifies a specific component to start, commonly a component in the same app.

### 2. What does an implicit Intent describe?

It describes an action and possibly data or a MIME type so Android can find a compatible handler.

### 3. Why pass an ID instead of an entire database object?

An ID is smaller and stable. The destination can load current authorized data from the repository.

### 4. Should an Intent-supplied record ID be trusted automatically?

No. Validate it and check authorization before loading or changing the record.

### 5. What does a chooser do?

It lets the user select a compatible app to handle an implicit action such as sharing.

## Exercises with solutions

### Exercise 1: Choose explicit or implicit

Your app opens its own profile screen. Which Intent type is appropriate in a multi-Activity design?

**Solution:** An explicit Intent, because the destination component is known.

### Exercise 2: Share a short message

What action and MIME type are suitable for sharing plain text?

**Solution:** Use `Intent.ACTION_SEND` and `text/plain`, then provide the text and show a chooser.

### Exercise 3: Handle a missing ID

An Intent has no `lesson_id`. What should the destination do?

**Solution:** Detect the invalid default, avoid loading a record, and show a safe fallback such as an error message or return navigation.

### Exercise 4: Reduce sensitive payload

A profile navigation Intent currently includes the user's password and full profile object. What should change?

**Solution:** Remove the password and full object. Pass a small profile identifier if needed, then load only authorized information through the data layer.

## Coding challenge: Open a lesson safely

### Task

Write pseudocode for opening a lesson detail route from a list. Validate the ID, check the signed-in user's access, and show an unavailable state if either check fails.

### Solved answer

```text
on lesson selected:
    navigate to lesson-details with lesson ID

on details destination opened:
    if lesson ID is missing or invalid:
        show unavailable state
    else:
        ask repository for lesson visible to current user
        if repository returns an authorized lesson:
            display lesson details
        else:
            show unavailable state
```

Illustrative Kotlin model function:

```kotlin
suspend fun loadVisibleLesson(id: Int, userId: String): Lesson? {
    if (id <= 0 || userId.isBlank()) return null
    return repository.findLessonForUser(id = id, userId = userId)
}
```

The repository must enforce the access rule. A valid numeric ID alone does not grant permission to read the record.

## Chapter recap

- Intents carry an action request between Android components or apps.
- Use explicit intents for known components and implicit intents for shared actions.
- Pass small identifiers and load current data in the destination.
- Validate input and authorization.
- Do not place secrets in Intent extras.

## References

- [Android Developers documentation](https://developer.android.com/guide); [Intents and intent filters](https://developer.android.com/guide/components/intents-filters)
