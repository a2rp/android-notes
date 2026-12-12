# Chapter 023 - Use Android Resources and Localization

## What is a resource?

A resource is an app asset or configuration value kept outside ordinary Kotlin logic. Resources can include strings, colors, images, icons, dimensions, and themes. Android packages them with the app and can select an appropriate version for the device configuration.

Keeping resources separate helps reuse, translation, and adaptation to different screen densities or device settings.

## Common resource locations

```text
app/src/main/res/
  drawable/
  mipmap/
  values/
  values-es/
  values-fr/
```

- `drawable` commonly stores images and vector artwork.
- `mipmap` commonly stores launcher icons.
- `values` stores XML values such as strings and colors.
- Qualified folders such as `values-es` can provide language-specific values.

The Android resource system uses generated identifiers in code, commonly through the `R` class. Avoid hand-editing generated resource identifiers.

## Store strings as resources

Example `res/values/strings.xml`:

```xml
<resources>
    <string name="app_name">Study Tracker</string>
    <string name="welcome_message">Welcome back</string>
    <string name="lesson_count">Lessons: %1$d</string>
</resources>
```

In Compose, retrieve a string resource rather than hard-coding user-facing text:

```kotlin
Text(text = stringResource(R.string.welcome_message))
```

For a formatted count:

```kotlin
Text(text = stringResource(R.string.lesson_count, count))
```

Resource formatting lets translators change word order without changing app logic.

## Localize text

Localization means adapting the app for different languages and regions. At minimum:

1. Move user-facing text into string resources.
2. Provide translated resource files for supported languages.
3. Avoid concatenating sentence fragments, because word order can vary by language.
4. Format dates, times, and numbers using locale-aware APIs.
5. Allow labels to grow because translated text may be longer.

Poor approach:

```kotlin
Text(text = "Hello " + userName + "!")
```

A better approach uses a complete resource string with a placeholder, so a translator can place the name naturally:

```xml
<string name="greeting">Hello, %1$s!</string>
```

Then retrieve it with the user name as the format argument.

## Provide color and dimension values

A values resource can define colors or dimensions:

```xml
<resources>
    <color name="brand_primary">#2457C5</color>
    <dimen name="screen_padding">16dp</dimen>
</resources>
```

Use theme-aware colors and spacing consistently. Avoid scattering unexplained raw values throughout the UI.

## Images and density

Use appropriate assets and formats for the purpose. Vector artwork scales cleanly for many icon uses. Raster images may need density-aware variants or careful sizing. Large images can increase package size and memory use, so resize and compress them for their display role.

Provide meaningful accessibility descriptions for informative images. Decorative images should not create redundant spoken output.

## Configuration-specific resources

Android can select resources based on configuration qualifiers such as language, screen density, or other supported device settings. The default resource should always exist as a fallback when a specialized version is absent.

For example, provide a default app name in `values/strings.xml` and a Spanish translation in `values-es/strings.xml`. If no Spanish-specific resource is available on a device, Android can fall back to the default value.

## Questions with solved answers

### 1. Why store app text in resources?

It centralizes text and supports translation, formatting, and consistent wording.

### 2. Why avoid building a sentence by joining fragments?

Languages may use a different word order, so a translator needs the whole sentence and its placeholders.

### 3. What is a resource fallback?

It is a default resource Android can use when no more specific configuration match exists.

### 4. Where are launcher icons commonly placed?

In the `mipmap` resource area.

### 5. Should a large photo be packaged at its original camera resolution?

Usually not. Resize and compress assets for their display size to reduce package size and memory use.

## Exercises with solutions

### Exercise 1: Add a string resource

Create a resource called `save_button` with the text `Save` and show it in Compose.

**Solution:**

```xml
<string name="save_button">Save</string>
```

```kotlin
Button(onClick = onSave) {
    Text(stringResource(R.string.save_button))
}
```

### Exercise 2: Format a count

Create a string resource for `3 tasks remaining` with a numeric placeholder.

**Solution:**

```xml
<string name="tasks_remaining">%1$d tasks remaining</string>
```

Retrieve it with `stringResource(R.string.tasks_remaining, 3)`. A production translation should account for plural forms, since some languages have multiple plural categories.

### Exercise 3: Find the localization problem

Why is `Text("Welcome " + name)` difficult to translate?

**Solution:** It splits one sentence into fragments and fixes the word order. Use a complete translatable resource with a placeholder instead.

### Exercise 4: Choose an asset type

Which asset is a better starting point for a simple scalable monochrome icon, a vector drawable or a large photo?

**Solution:** A vector drawable, because it can scale cleanly and a photo is not suited to a simple icon.

## Coding challenge: Localized lesson summary

### Task

Define a resource string for a lesson title and its duration. Show a Compose snippet that uses it. Explain how to provide another language.

### Solved answer

Default `strings.xml`:

```xml
<resources>
    <string name="lesson_summary">%1$s - %2$d minutes</string>
</resources>
```

Compose:

```kotlin
Text(text = stringResource(R.string.lesson_summary, lesson.title, lesson.minutes))
```

A translated resource file in a language-qualified `values` folder should define the same resource name with an appropriately translated sentence and placeholder order. The default version remains available as a fallback.

## Chapter recap

- Resources keep strings, images, colors, and dimensions organized.
- User-facing text belongs in translatable resources.
- Placeholders let translators adjust word order.
- Provide sensible default resources and optional locale-specific versions.
- Size assets for their actual use and accessibility needs.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
