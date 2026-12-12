# Chapter 127 - Record and Manage Media

Recording audio or video requires careful coordination between permissions, hardware, storage, lifecycle, and user consent. A recording feature should make its state visible, let the user stop promptly, and clean up resources if setup or recording fails.

## Choose an appropriate capture API

For camera features, CameraX is often a practical choice because it provides lifecycle-aware camera use cases. For audio capture, `MediaRecorder` can record supported audio sources and encodings. Select formats supported by the devices and product requirements, and test on real hardware.

Before opening the microphone or camera, request the relevant runtime permission in context. Explain what will be recorded and when recording begins. Do not start recording merely because a screen appeared.

## Model the recording lifecycle

Represent states such as idle, preparing, recording, stopping, saved, and failed. The UI should show an obvious recording indicator and elapsed time. Stop cleanly when the user presses stop, when the owner is removed, or when the system revokes access. Handle calls such as `prepare()` and `start()` that can fail.

```kotlin
class AudioRecorder(private val outputFile: File) {
    private var recorder: MediaRecorder? = null

    fun start() {
        val instance = MediaRecorder()
        try {
            instance.setAudioSource(MediaRecorder.AudioSource.MIC)
            instance.setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
            instance.setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
            instance.setOutputFile(outputFile.absolutePath)
            instance.prepare()
            instance.start()
            recorder = instance
        } catch (error: Exception) {
            instance.release()
            outputFile.delete()
            throw error
        }
    }

    fun stop(): Boolean {
        val instance = recorder ?: return false
        return try {
            instance.stop()
            true
        } catch (_: RuntimeException) {
            outputFile.delete()
            false
        } finally {
            instance.reset()
            instance.release()
            recorder = null
        }
    }
}
```

This simplified example uses a platform constructor and illustrates cleanup. On newer platform versions, use the appropriate constructor and app configuration. Recording may fail, and stopping too soon can produce an invalid file, so production code should report failure and verify the output.

## Save media in a user-appropriate location

Use app-specific storage for temporary or private working files. Use `MediaStore` when the user expects the recording to appear in shared media apps. Set the right MIME type and display name, and publish the item only after recording succeeds. Avoid requesting broad storage access for a single media item when a scoped API is sufficient.

Keep sensitive recordings private unless the user explicitly chooses to share them. Delete incomplete temporary output after failure, and do not overwrite an existing file silently.

## Handle lifecycle and background behavior

A screen-owned recording should stop or pause according to the feature policy when the screen goes away. If recording must continue in the background, it must follow Android's foreground service and microphone use requirements for the target SDK. Show an ongoing notification and a clear stop action where required.

Camera and recorder objects should have one owner. Release them after stopping and when setup fails. Test interruptions such as a phone call, permission revocation, app process death, low storage, and another app taking the camera.

## Questions with answers

1. **When should a recording start?** After the user understands the feature and explicitly starts it.
2. **Why show a visible recording indicator?** It tells the user when capture is active and supports trust and control.
3. **Where should a private draft recording be saved?** In app-specific storage until the user chooses to export or share it.
4. **What should happen if recording setup fails?** Release the recorder, remove incomplete output, and show a useful error.
5. **Can a screen silently continue recording in the background?** No. Background capture must follow platform requirements and the user's clear expectations.

## Solved exercises

1. **The app leaves an empty file after `prepare()` fails.** Release the recorder, delete the incomplete output, and report the failure.
2. **A recording continues after the user navigates away from a screen that promised foreground-only capture.** Stop it during the owning lifecycle transition and update the UI to a completed or cancelled state.
3. **The app asks for all-files storage access to save a single audio recording.** Use app-specific storage or `MediaStore` according to whether the recording is private or user-visible.
4. **A video file is published before recording finishes.** Write to a pending or temporary destination, then publish after successful completion.

## Solved coding challenge: build a safe media filename

Create a timestamp-based filename from a user-provided label by removing unsafe characters and limiting the label length.

```kotlin
fun mediaFileName(label: String, timestamp: Long): String {
    val safeLabel = label
        .lowercase()
        .filter { it.isLetterOrDigit() || it == '-' || it == '_' }
        .take(32)
        .ifBlank { "recording" }
    return "${safeLabel}_$timestamp.m4a"
}
```

This avoids path separators and control characters, but a filename is not a complete storage security boundary. Save it inside an app-controlled directory or use `MediaStore` rather than concatenating it into an arbitrary path.

## Chapter recap

Recording features need explicit user action, clear state, safe storage, and reliable resource cleanup. Handle failures and interruptions, use scoped storage, and follow the platform's foreground capture rules when recording continues beyond the screen.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
