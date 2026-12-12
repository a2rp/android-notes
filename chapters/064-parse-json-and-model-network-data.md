# Chapter 064 - Parse JSON and Model Network Data

A server response arrives as bytes or text. A JSON converter parses that text into Kotlin values. Good models match the API contract while protecting the rest of the app from missing, renamed, or unexpected fields.

## Match JSON to a Kotlin model

Given this JSON:

```json
{
  "lesson_id": 12,
  "lesson_title": "State basics",
  "minutes": 20,
  "tags": ["compose", "state"]
}
```

A Kotlin serialization model can map the snake-case keys:

```kotlin
@Serializable
data class LessonDto(
    @SerialName("lesson_id") val id: Int,
    @SerialName("lesson_title") val title: String,
    @SerialName("minutes") val durationMinutes: Int? = null,
    val tags: List<String> = emptyList()
)
```

DTO fields should reflect the external shape. Defaults and nullable types handle fields that may be absent or null, when allowed by the contract.

## Configure parsing

```kotlin
val json = Json {
    ignoreUnknownKeys = true
    coerceInputValues = true
}
```

Ignoring unknown keys allows the app to tolerate extra fields, but required fields still need valid values. Do not enable lenient parsing indiscriminately. Validate the actual API rules and use strictness where malformed data should be detected.

## Separate DTO from domain model

```kotlin
data class Lesson(
    val id: Int,
    val name: String,
    val durationLabel: String
)

fun LessonDto.toDomain(): Lesson = Lesson(
    id = id,
    name = title.trim(),
    durationLabel = durationMinutes?.let { "$it minutes" } ?: "Duration unknown"
)
```

The domain model uses app language and rules. The DTO can change when the remote API changes without forcing every UI component to change.

## Handle malformed or partial data

- Required ID missing: parsing should fail or mapping should reject the item.
- Optional description missing: use `String?` or a deliberate default.
- Empty array: treat it as an empty collection, not a null collection, if appropriate.
- Unknown enum value: consider a fallback such as `UNKNOWN` so new server values do not crash an older client.
- Wrong type, such as a number where a string is expected: report a parsing/data error, rather than silently inventing a value.

## Parse a list response

Many converters handle collection responses automatically:

```kotlin
@Serializable
data class LessonListDto(val items: List<LessonDto> = emptyList())

@GET("lessons")
suspend fun getLessons(): LessonListDto
```

Then map at the repository boundary:

```kotlin
suspend fun getLessons(): List<Lesson> = api.getLessons().items.map { it.toDomain() }
```

## Questions with answers

1. **What is a DTO?** A model shaped to carry data across a boundary such as an API.
2. **What does `@SerialName` do?** Maps a Kotlin property to a differently named serialized field.
3. **Should an optional server field always be a non-null String?** No. Use a nullable type or a safe default according to the contract.
4. **Why map DTOs to domain models?** To isolate app logic and UI from external naming and representation.
5. **What does ignoring unknown JSON keys help with?** It can let an older app accept responses that include additional fields.

## Solved exercises

1. **Map `user_name` to `userName`.**

   ```kotlin
   @SerialName("user_name") val userName: String
   ```

2. **A response may omit `summary`. Model it.** `val summary: String? = null`.
3. **A collection field can be absent and should act empty.** `val tags: List<String> = emptyList()`.
4. **Where should an API's `display_name` become app's `title`?** In a mapper from DTO to domain model.

## Solved coding challenge: robust course model

```kotlin
@Serializable
data class CourseDto(
    @SerialName("course_id") val id: Int,
    @SerialName("display_name") val title: String,
    val description: String? = null,
    val lessons: List<LessonDto> = emptyList()
)

data class Course(
    val id: Int,
    val title: String,
    val description: String,
    val lessonTitles: List<String>
)

fun CourseDto.toDomain() = Course(
    id = id,
    title = title.trim(),
    description = description?.trim().orEmpty(),
    lessonTitles = lessons.map { it.title }
)
```

The mapper converts absent descriptions to an empty display value and exposes only the lesson information this app model needs. If a blank description has different meaning from a missing one, preserve that distinction instead.

## Chapter recap

Model serialized data deliberately. Map field names, handle optional values and unknown keys according to the API contract, and convert DTOs into domain models at the data boundary.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
