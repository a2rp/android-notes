# Chapter 062 - Understand HTTP and JSON for Android Apps

Many Android apps exchange information with a server. HTTP defines how a client asks for a resource and how a server replies. JSON is a common text format for representing structured data.

## Request and response

A request usually contains a method, a path, headers, and sometimes a body. A response contains a status code, headers, and sometimes a body.

Example request concept:

```text
GET /lessons/42
Accept: application/json
```

Example JSON response:

```json
{
  "id": 42,
  "title": "Kotlin basics",
  "published": true
}
```

The Android app parses the response into a Kotlin model, validates what it needs, and shows a UI state. Do not assume the response always succeeds or contains every expected field.

## Common HTTP methods

- `GET` reads data and should not change server state.
- `POST` submits data or creates a resource.
- `PUT` commonly replaces a resource representation.
- `PATCH` changes selected fields.
- `DELETE` requests removal.

Choose a method based on the operation. Reading a list should not use a destructive method.

## Status code families

- `2xx` means the request succeeded, such as `200 OK` or `201 Created`.
- `3xx` indicates redirection or caching behavior.
- `4xx` means the request or caller context has a problem, such as `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, or `404 Not Found`.
- `5xx` means the server failed to fulfill a valid request.

A network timeout is different from an HTTP error. A timeout may have no response status at all.

## JSON values

JSON supports objects, arrays, strings, numbers, booleans, and `null`.

```json
{
  "name": "Mira",
  "scores": [8, 9, 10],
  "active": true,
  "nickname": null
}
```

Object keys are strings. Arrays may contain multiple values. Be careful with optional fields and numeric types when mapping JSON to Kotlin.

## Kotlin model example

Using Kotlin serialization:

```kotlin
@Serializable
data class LessonDto(
    val id: Int,
    val title: String,
    val published: Boolean = false
)
```

A DTO (data transfer object) describes the shape of data crossing the API boundary. A domain model can be separate if the app needs a more stable internal representation.

## Headers and content types

Headers carry metadata. `Accept` tells the server which response format the client can handle. `Content-Type` describes the request body format. For JSON requests, a client typically marks the body as `application/json`.

Do not put passwords or long-lived secrets in URLs. URLs can appear in logs, browser history, and monitoring systems. Use secure transport and appropriate authentication mechanisms.

## A good client flow

1. Build a request with the correct method and parameters.
2. Send it off the main thread.
3. Handle connection failures and timeouts.
4. Check the HTTP status.
5. Parse a valid response body.
6. Map it to an app model.
7. Update the UI with loading, success, empty, or error state.

## Questions with answers

1. **What does `GET` usually do?** Reads a resource without changing server state.
2. **What is the difference between `401` and `403`?** `401` means valid authentication is missing or invalid; `403` means the caller is recognized but not allowed to perform the action.
3. **Can JSON represent a missing value explicitly?** Yes, JSON has `null`; an absent key is also possible and should be handled by the parser/model.
4. **Does a timeout have an HTTP status?** Usually no, because a response may never have arrived.
5. **What does `Content-Type` describe?** The format of the request or response body.

## Solved exercises

1. **Choose the method to fetch a profile.** `GET`.
2. **Choose the method to submit a new comment.** Usually `POST`.
3. **A request returns 404. What does it indicate?** The requested resource was not found, or the route does not identify an available resource.
4. **A JSON field can be absent. What should the model do?** Represent it as optional or provide a safe default when that matches the API contract.
5. **The app has no connection. Should it show “server returned 500”?** No. Show a connection or timeout error because there was no server response.

## Solved coding challenge: decode a lesson JSON model

```kotlin
@Serializable
data class LessonDto(
    val id: Int,
    val title: String,
    val durationMinutes: Int? = null,
    val published: Boolean = false
)

fun LessonDto.displayLabel(): String {
    val duration = durationMinutes?.let { " - ${it} min" } ?: ""
    return title + duration
}
```

For `LessonDto(42, "Kotlin basics", 15, true)`, `displayLabel()` returns `Kotlin basics - 15 min`. The nullable duration safely handles an omitted duration field.

## Chapter recap

HTTP requests and responses carry data and status. JSON represents structured values. Use suitable methods, interpret status codes, model optional fields carefully, and keep network work away from the UI thread.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
