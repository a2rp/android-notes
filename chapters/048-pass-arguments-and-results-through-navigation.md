# Chapter 048 - Pass Arguments and Results Through Navigation

## Pass only what the destination needs

A destination may need an identifier, a filter, or a small mode value. Keep route arguments small and predictable. Load larger records from a repository after navigation.

```text
lesson detail route receives lessonId -> ViewModel asks repository for current lesson
```

Validate every argument. It may be absent, malformed, outdated, or supplied by an external entry path such as a deep link.

## Route arguments

A route can declare an argument and its expected type through the navigation library. The exact syntax depends on the library version. Conceptually:

```text
route: lesson/{lessonId}
argument: lessonId is a Long
```

When navigating, encode or pass the value using the library's supported mechanism. Avoid building routes by concatenating untrusted text without encoding.

## Return a result to a previous destination

Sometimes a child destination collects a small choice, such as a selected filter. It can return a result through a shared navigation state mechanism or a state holder associated with the navigation graph.

A conceptual flow:

```text
Filter screen saves selected value into previous destination's saved state
Filter screen pops from back stack
Previous screen observes the result and updates its UI
```

Clear the result after consuming it if the state mechanism would otherwise deliver it again after restoration.

For system activities, such as selecting a document or requesting a media capture flow, use the modern Activity Result APIs with a registered contract. Do not use deprecated request-code patterns in new code.

## Share state versus return a result

Use a navigation result for a small one-time value returned to a previous screen. Use a shared ViewModel or repository when multiple screens need ongoing shared state. Do not pass secrets or large objects through navigation state.

## Type-safe parsing and validation

If a route uses text values, parse them safely:

```kotlin
fun parseLessonId(raw: String?): Long? {
    val id = raw?.toLongOrNull() ?: return null
    return id.takeIf { it > 0 }
}
```

A valid ID still does not prove the current user is authorized to access the record. Authorization belongs in the data layer.

## Questions with solved answers

### 1. What should a detail route carry?

Usually a small stable identifier, with the destination loading the record from a repository.

### 2. How should malformed route input be handled?

Parse safely, reject invalid values, and show a clear unavailable state without crashing.

### 3. When is a navigation result suitable?

For a small value returned from a child destination to a previous destination, such as a chosen filter.

### 4. When is a shared state holder more suitable?

When multiple screens need ongoing shared state rather than a one-time return value.

### 5. What is the modern approach for receiving results from a system Activity?

Use the Activity Result APIs and a registered contract.

## Exercises with solutions

### Exercise 1: Parse an ID

Parse `"42"` as a positive Long, returning null for invalid input.

**Solution:**

```kotlin
val id = "42".toLongOrNull()?.takeIf { it > 0 }
```

The result is `42L`.

### Exercise 2: Choose argument or shared state

A filter dialog returns one selected category to the list screen. What is a reasonable mechanism?

**Solution:** Return the selected category through a navigation result or callback, then update the list screen state.

### Exercise 3: Avoid a large route payload

A route currently includes a serialized 100-item list. What should it pass instead?

**Solution:** Pass a small stable identifier or query, then load the items from the repository.

### Exercise 4: Prevent repeated result handling

A filter value is shown again after returning to the screen a second time. What should you check?

**Solution:** Ensure the one-time result is consumed and cleared after handling, or model the state as persistent selection rather than a one-time event.

## Coding challenge: Return a selected category

### Task

Write pseudocode for a list screen that opens a category picker, receives one category, filters its data, and avoids treating the result as authorization.

### Solved answer

```text
List screen launches category picker
Picker returns selected category identifier
List screen validates that the category identifier is recognized
List screen updates its filter state
Repository loads or filters items for that category and current user
UI renders matching authorized items
Clear the one-time navigation result after consuming it
```

The returned category controls filtering only. The repository still enforces which records the signed-in user may access.

## Chapter recap

- Pass small typed arguments and validate them at the destination.
- Load full data through a repository.
- Use a navigation result for small one-time return values.
- Use shared state for ongoing shared data.
- Use Activity Result APIs for system interactions and keep authorization in the data layer.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
