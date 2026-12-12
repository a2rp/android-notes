# Chapter 061 - Work with Files and App Storage

Android apps often need to save files such as exported reports, downloaded images, or a draft attachment. Pick storage based on who owns the file and whether it must remain after uninstall.

## Storage choices

- **Internal app-specific storage:** private to the app and removed when the app is uninstalled. Good for private drafts and cached files.
- **App-specific external storage:** suitable for larger app-owned files. It is still associated with the app and normally removed on uninstall. Availability can vary.
- **Shared user storage:** use the system's document or media picker when the user wants to choose a file or share content with other apps.
- **Database:** use Room for structured records and queries, not as a replacement for arbitrary large files.
- **Cache:** temporary data that the app can recreate. The system may remove it when storage is low.

Never assume a file path is permanent or that external storage is always available.

## Write a small private text file

```kotlin
fun saveNote(context: Context, text: String) {
    context.openFileOutput("daily-note.txt", Context.MODE_PRIVATE).use { stream ->
        stream.write(text.toByteArray(Charsets.UTF_8))
    }
}
```

`use` closes the stream even if writing fails. `MODE_PRIVATE` makes the file private to the app. For new asynchronous code, perform file operations off the main thread.

## Read it safely

```kotlin
fun readNote(context: Context): String? {
    return try {
        context.openFileInput("daily-note.txt")
            .bufferedReader(Charsets.UTF_8)
            .use { it.readText() }
    } catch (_: FileNotFoundException) {
        null
    }
}
```

A missing file is a normal first-run condition, not necessarily an app error. Convert expected failures into a useful UI state.

## App-specific files directory

```kotlin
fun writeReport(context: Context, content: ByteArray): File {
    val folder = context.getExternalFilesDir("reports") ?: context.filesDir
    return File(folder, "report.bin").apply {
        writeBytes(content)
    }
}
```

The nullable result from `getExternalFilesDir` means a fallback is needed. Check available space and handle write failures for large files.

## Cache files

```kotlin
val previewFile = File(context.cacheDir, "preview.tmp")
previewFile.writeText("temporary preview")
```

Caches should be reproducible. Do not store the only copy of user-created content there.

## Let the user select a document

Use Android's document picker through the Activity Result APIs. The picker grants access to the selected URI, so prefer reading from that URI instead of trying to guess a filesystem path.

```kotlin
val pickDocument = rememberLauncherForActivityResult(
    contract = ActivityResultContracts.OpenDocument()
) { uri: Uri? ->
    if (uri != null) {
        // Open the selected content with contentResolver.
    }
}

Button(onClick = { pickDocument.launch(arrayOf("text/plain")) }) {
    Text("Choose a text file")
}
```

A URI is an access handle, not necessarily a real file path. Use `contentResolver.openInputStream(uri)` and close the returned stream.

## Safety and reliability

- Do not hard-code private information into a public shared file.
- Validate names and avoid accepting path fragments from untrusted input.
- Prefer atomic replacement for important files: write a temporary file, then rename it after a successful write.
- Close streams with `use`.
- Handle `IOException`, missing files, permission revocation, and low storage.
- Avoid broad storage permissions when a picker can give access to exactly one chosen item.
- Do not place secrets in ordinary files without a suitable encryption and key-management design.

## Questions with answers

1. **Where should a private draft that disappears on uninstall go?** Internal app-specific storage.
2. **Where should structured searchable tasks go?** A database such as Room.
3. **Should cache store the user's only copy of a document?** No, cache is disposable.
4. **Why use a document picker URI instead of guessing a path?** The system grants access to the chosen content, which might not map to a normal file path.
5. **Why close streams?** Closing releases resources and ensures buffered data is flushed.

## Solved exercises

1. **Choose storage for thumbnails that can be recreated.** Cache directory.
2. **Choose storage for a user-selected PDF to share.** Use a document picker and retain/use its URI according to the granted access.
3. **Handle a missing saved note.** Return `null` or a default empty note and show an empty state rather than crashing.
4. **A 2 GB export fails halfway. Name two safeguards.** Check available space and catch I/O errors; for important content, write to a temporary file and only replace the final file after success.

## Solved coding challenge: save and load a draft

```kotlin
class DraftStore(private val context: Context) {
    private val fileName = "draft.txt"

    suspend fun save(text: String): Result<Unit> = runCatching {
        withContext(Dispatchers.IO) {
            context.openFileOutput(fileName, Context.MODE_PRIVATE).use { out ->
                out.write(text.toByteArray(Charsets.UTF_8))
            }
        }
    }

    suspend fun load(): Result<String> = runCatching {
        withContext(Dispatchers.IO) {
            context.openFileInput(fileName).bufferedReader().use { it.readText() }
        }
    }
}
```

The caller can display a blank draft if `load()` fails because the file does not exist yet. A production app may distinguish “not found” from other I/O failures for better diagnostics.

## Chapter recap

Choose storage by ownership, lifetime, and access needs. Use internal storage for private app files, cache only for recreatable data, Room for structured records, and system pickers for user-selected shared documents.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
