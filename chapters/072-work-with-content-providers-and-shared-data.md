# Chapter 072 - Work with Content Providers and Shared Data

A content provider offers a structured way for an app to expose or access data through content URIs. The provider controls which records and operations are available. Android uses providers for shared content such as contacts, media, and documents.

## Content URI basics

A content URI identifies a provider and a path to a data collection or item. Treat it as an opaque address. Do not assume it maps to a filesystem path.

A provider may support operations such as query, insert, update, and delete through `ContentResolver`. The exact columns and permissions depend on that provider's contract.

## Query using ContentResolver

```kotlin
val projection = arrayOf(
    MediaStore.Images.Media._ID,
    MediaStore.Images.Media.DISPLAY_NAME
)

contentResolver.query(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    projection,
    null,
    null,
    "${MediaStore.Images.Media.DATE_ADDED} DESC"
)?.use { cursor ->
    val idColumn = cursor.getColumnIndexOrThrow(MediaStore.Images.Media._ID)
    val nameColumn = cursor.getColumnIndexOrThrow(MediaStore.Images.Media.DISPLAY_NAME)
    while (cursor.moveToNext()) {
        val id = cursor.getLong(idColumn)
        val name = cursor.getString(nameColumn)
        // Map selected values into an app model.
    }
}
```

Use a small projection to retrieve only needed columns. Close cursors with `use`, handle an unavailable or empty result, and perform substantial queries away from the main thread.

## Prefer system pickers for user-selected content

If the user wants to select a photo or document, a system picker often grants access to only that chosen item. This is more privacy-friendly than asking for broad access to the user's entire library.

Use the returned URI with `ContentResolver.openInputStream(uri)` or an appropriate typed API. Do not convert the URI to a guessed file path.

## Share a file with another app

Use a content URI and grant temporary read access rather than exposing a raw private filesystem path. A provider such as `FileProvider` can create a shareable URI for an app-owned file.

```kotlin
val shareIntent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_STREAM, contentUri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}
startActivity(Intent.createChooser(shareIntent, "Share file"))
```

Restrict which directories the provider exposes. Sharing a URI grants access to the addressed content, so share only the intended file.

## Provider security

- Request only the permissions needed for the operation.
- Check permission failures and handle revoked access.
- Validate user-provided identifiers and query arguments.
- Never expose private app files through a broadly accessible provider.
- Use parameterized selection arguments rather than concatenating user input into a query.

## Questions with answers

1. **What does a content URI represent?** A provider-controlled address for a collection or item.
2. **Can every content URI be treated as a filesystem path?** No. Use the content resolver APIs.
3. **Why use a projection?** It limits the query to columns the app actually needs.
4. **How should a private file be shared?** Share a controlled content URI and grant temporary access.
5. **Why prefer a system picker for a single document?** It gives access to the chosen document without broad library access.

## Solved exercises

1. **A user selects a PDF from a document picker. How should the app read it?** Open an input stream from the returned URI using `ContentResolver`.
2. **A query returns a cursor. What must the app do?** Close it reliably, for example with `use`.
3. **A share intent exposes `/data/user/.../secret.txt` as plain text. Is this appropriate?** No. Use a restricted content URI with a read grant.
4. **The app needs only media names and IDs.** Query only those columns in the projection.

## Solved coding challenge: read selected text content

```kotlin
suspend fun readText(context: Context, uri: Uri): Result<String> = runCatching {
    withContext(Dispatchers.IO) {
        context.contentResolver.openInputStream(uri)?.bufferedReader()?.use { it.readText() }
            ?: error("The selected document is unavailable")
    }
}
```

The function reads using the granted URI permission, closes the stream, and reports failure when access is unavailable. A UI should show a friendly message and allow selecting the document again if permission was revoked.

## Chapter recap

Content providers share data through controlled URIs. Query only needed data, close cursors and streams, use picker access for user-selected items, and share app files through restricted content URIs.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
