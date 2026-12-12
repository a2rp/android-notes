# Chapter 128 - Share and Open Files with Intents

Android apps exchange files through content URIs and system pickers. A URI identifies content that another app or provider can read under a granted permission. Avoid exposing private filesystem paths or granting broad storage access for a single file.

## Let the user choose a file

Use the Storage Access Framework when the user should choose an existing document or a destination. `ACTION_OPEN_DOCUMENT` asks for a document, while `ACTION_CREATE_DOCUMENT` asks where to create one.

```kotlin
private val openTextDocument = registerForActivityResult(
    ActivityResultContracts.OpenDocument()
) { uri: Uri? ->
    if (uri != null) {
        contentResolver.openInputStream(uri)?.use { input ->
            val text = input.bufferedReader().use { it.readText() }
            showImportedText(text)
        }
    }
}

fun chooseTextFile() {
    openTextDocument.launch(arrayOf("text/*"))
}
```

The picker may return no URI if the person cancels. Handle that as a normal outcome. For large files, do not read the entire file into memory; stream or process it in the background.

## Share a file safely

Use `FileProvider` for app-owned files. It creates a content URI and grants temporary access to the receiving app. Configure provider paths narrowly, grant only read or write access that is needed, and avoid exposing an entire private directory.

```kotlin
fun shareReport(context: Context, file: File) {
    val uri = FileProvider.getUriForFile(
        context,
        "${context.packageName}.fileprovider",
        file
    )

    val sendIntent = Intent(Intent.ACTION_SEND).apply {
        type = "application/pdf"
        putExtra(Intent.EXTRA_STREAM, uri)
        clipData = ClipData.newUri(context.contentResolver, "Report", uri)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }

    context.startActivity(Intent.createChooser(sendIntent, "Share report"))
}
```

The app must declare and configure the matching `FileProvider` in its manifest and XML paths resource. Never use a `file://` URI for cross-app sharing. Verify the MIME type matches the actual content.

## Receive shared content

An Activity can declare an intent filter for supported content types and actions. When receiving a URI, validate the action and MIME type, use `ContentResolver` to read the stream, and handle permission or I/O failures. Treat all received filenames and bytes as untrusted input.

Copy content to app storage only when needed. If long-running work needs access beyond the current grant, check whether the selected document supports a persistable URI permission and take it only when appropriate.

## Protect file handling

- Enforce maximum file sizes before loading content into memory.
- Validate file structure, not only its extension or claimed MIME type.
- Use generated internal filenames rather than trusting external names as paths.
- Handle duplicate names and cancelled operations.
- Do not log private document paths or content.
- Show a clear confirmation before importing or replacing user data.

## Questions with answers

1. **Why use a content URI instead of a filesystem path?** A content URI supports provider-managed access and temporary grants without exposing private paths.
2. **What does the document picker return when a user cancels?** No URI. Treat cancellation as a normal result.
3. **Why include a URI permission flag when sharing?** It grants the receiving app temporary access to the selected content.
4. **Is a `.pdf` filename proof that a file contains a valid PDF?** No. Validate the data format before processing it.
5. **How should large files be handled?** Stream them or process in bounded chunks rather than loading all bytes into memory.

## Solved exercises

1. **The app shares `/data/user/0/.../report.pdf` as a file URI.** Share a `FileProvider` content URI and grant temporary read permission.
2. **The import feature reads a 2 GB video into a byte array.** Stream the URI through `ContentResolver` and enforce suitable size and processing limits.
3. **An imported name contains `../../settings`.** Generate an internal filename and never use an external name as a filesystem path.
4. **The app assumes the picker always returns a URI.** Handle null as cancellation and avoid continuing the import flow.

## Solved coding challenge: copy a selected URI with a size limit

Copy a content URI into an output stream, stopping if it exceeds a maximum size. The caller owns and closes the streams.

```kotlin
fun copyWithLimit(input: InputStream, output: OutputStream, limitBytes: Long) {
    require(limitBytes >= 0)
    val buffer = ByteArray(8 * 1024)
    var copied = 0L

    while (true) {
        val count = input.read(buffer)
        if (count < 0) break
        copied += count
        require(copied <= limitBytes) { "File is too large" }
        output.write(buffer, 0, count)
    }
}
```

If the limit is exceeded, discard the partial destination. Run file I/O off the main thread and close both streams with `use` at the call site.

## Chapter recap

Use Android document pickers and content URIs for file access and sharing. Grant the least access needed, stream large files, validate untrusted content, and avoid exposing private paths.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
