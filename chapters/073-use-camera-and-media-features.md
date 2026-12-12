# Chapter 073 - Use Camera and Media Features

Camera and media features touch personal data. Ask for access only when the user starts a feature that needs it, explain why access helps, and handle denial gracefully. For one-time selection, use the system photo picker instead of requesting broad library access.

## Choose the right approach

- **Take a photo or record video:** use a camera API such as CameraX for in-app preview and capture.
- **Pick existing media:** use the system photo picker when available.
- **Capture through another camera app:** an intent can delegate capture when a custom in-app camera is unnecessary.
- **Play audio or video:** use a media playback API suited to the format and lifecycle.

Do not assume the camera is present, available, or free from another app's use. Handle configuration and permission failures.

## Request camera permission in context

Request camera permission when the person taps a camera action, not on the first launch without explanation. If denied, offer a clear alternative such as choosing an existing image. Follow current permission requirements for the target platform and feature.

## CameraX preview and capture concept

A camera screen usually binds a preview use case and an image capture use case to a lifecycle owner. Keep camera operations out of composable rendering. A controller or ViewModel can represent states such as permission needed, initializing, ready, capturing, and error.

```kotlin
sealed interface CameraUiState {
    data object PermissionRequired : CameraUiState
    data object Starting : CameraUiState
    data object Ready : CameraUiState
    data object Capturing : CameraUiState
    data class Error(val message: String) : CameraUiState
}
```

The camera provider should be unbound when the owning lifecycle stops or the feature closes.

## Select media with a picker

```kotlin
val pickImage = rememberLauncherForActivityResult(
    contract = ActivityResultContracts.PickVisualMedia()
) { uri: Uri? ->
    if (uri != null) {
        // Display or process the selected image through its URI.
    }
}

Button(onClick = {
    pickImage.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
}) {
    Text("Choose image")
}
```

The returned URI represents granted access. Use an image-loading library or content resolver rather than trying to derive a path.

## Store captured media

Decide whether a capture belongs privately to the app or should appear in shared media. Use app-specific storage for private drafts. If the user explicitly saves or exports media, write to an appropriate shared destination with platform APIs. Handle limited storage and failed writes.

## Questions with answers

1. **What should be used for choosing one existing photo?** A system photo picker when available.
2. **When should camera permission be requested?** In context, when the user chooses the camera feature.
3. **Should a camera session stay bound after leaving its screen?** Usually no. Tie it to the lifecycle and release it when the feature stops.
4. **Is a returned media URI necessarily a filesystem path?** No. Use the URI through supported APIs.
5. **What alternative can be shown if camera permission is denied?** Let the user choose an existing image or continue without a photo when the feature permits.

## Solved exercises

1. **A profile screen lets users select one avatar image.** Use the photo picker.
2. **A custom barcode scanner needs live camera preview.** Use a camera API with an in-context permission request and lifecycle-bound session.
3. **The app crashes when another app occupies the camera.** Model camera initialization errors and provide retry or a fallback.
4. **The user declines access.** Do not block unrelated app features; offer a non-camera route.

## Solved coding challenge: safe image picker launch

```kotlin
@Composable
fun AvatarPicker(onSelected: (Uri) -> Unit) {
    val picker = rememberLauncherForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri -> if (uri != null) onSelected(uri) }

    Button(onClick = {
        picker.launch(
            PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)
        )
    }) {
        Text("Choose avatar")
    }
}
```

The callback runs only when a URI is selected. The parent can store the URI or copy the chosen image into private storage if durable access is needed, and should handle read failures.

## Chapter recap

Choose CameraX for in-app capture, a system picker for selecting existing media, and context-aware permission requests. Treat media URIs as handles, bind camera work to lifecycle, and provide alternatives when access is denied.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
