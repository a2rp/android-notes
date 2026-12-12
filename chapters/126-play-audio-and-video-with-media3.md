# Chapter 126 - Play Audio and Video with Media3

Media playback includes more than starting a file. A reliable player must manage preparation, buffering, playback state, audio focus, lifecycle, controls, and errors. AndroidX Media3 provides a modern set of libraries for common playback needs.

## Model the playback states

The interface should distinguish idle, preparing, buffering, ready, playing, paused, ended, and failed states. Show progress when useful, disable actions that cannot work yet, and report errors with a retry or recovery path. Do not infer playback state from a button's last click; observe the player state.

## Create and release a player

Add the Media3 ExoPlayer dependency to the app. Create the player for the screen or playback service that owns it, attach a listener, and release it when that owner no longer needs it.

```kotlin
class PreviewActivity : AppCompatActivity() {
    private var player: ExoPlayer? = null

    override fun onStart() {
        super.onStart()
        player = ExoPlayer.Builder(this).build().also { instance ->
            instance.addListener(object : Player.Listener {
                override fun onPlaybackStateChanged(state: Int) {
                    updatePlaybackUi(state, instance.isPlaying)
                }

                override fun onPlayerError(error: PlaybackException) {
                    showPlaybackError(error.errorCodeName)
                }
            })
            instance.setMediaItem(MediaItem.fromUri(previewUri))
            instance.prepare()
        }
    }

    override fun onStop() {
        player?.release()
        player = null
        super.onStop()
    }
}
```

This Activity-owned example is suitable for a short foreground preview. Long-running music playback should generally use a Media3 playback service so the player can continue outside the screen according to platform rules.

## Display video in Compose

Media3's UI modules include a player view that can be hosted from Compose with `AndroidView`. Keep the player lifecycle separate from the composable view lifecycle and release it through the owner that created it.

```kotlin
@Composable
fun VideoSurface(player: Player, modifier: Modifier = Modifier) {
    AndroidView(
        modifier = modifier,
        factory = { context ->
            PlayerView(context).apply { this.player = player }
        },
        update = { view -> view.player = player }
    )
}
```

Add the Media3 UI module used by `PlayerView`. For a complete screen, include accessible play, pause, seek, and captions controls where relevant.

## Handle focus and background playback

For foreground audio, respond appropriately when audio focus changes or another app starts playback. Media3 can manage much of this integration when configured correctly. For playback that continues in the background, use a `MediaSessionService` and follow foreground service type, notification, and permission requirements for the target Android version.

Do not start hidden background playback unexpectedly. Make controls available through the notification and system media surfaces, and stop or pause playback when the user chooses to do so.

## Make playback robust

- Use supported media formats and validate sources.
- Handle network loss, buffering, and playback errors.
- Avoid logging private media URLs or access tokens.
- Preserve a reasonable playback position when the product requires it.
- Test audio focus changes, headphone removal, screen rotation, and service recreation.
- Provide captions or other accessible alternatives when the content needs them.

## Questions with answers

1. **Why use a player listener?** It keeps the UI aligned with actual playback state, buffering, and errors.
2. **Should an Activity keep an ExoPlayer forever?** No. Give the player a clear owner and release it when no longer needed.
3. **How should music continue after its screen closes?** Use a compliant playback service and media session rather than keeping an Activity alive.
4. **Why respond to audio focus?** Other apps and system events may need playback to pause, duck, or stop.
5. **What should happen after a playback error?** Show a useful state and a safe retry or alternative action, rather than leaving controls misleading.

## Solved exercises

1. **A preview player leaks after leaving the screen.** Release it from the screen owner and clear the reference.
2. **The play button says pause while the player is buffering.** Render controls from observed player state and expose buffering separately.
3. **A music app keeps an Activity alive for background audio.** Move playback ownership to a Media3 service and connect the UI through a media controller.
4. **A signed media URL appears in logs after an error.** Redact the URL and log a safe error category instead.

## Solved coding challenge: format a playback duration

Convert a non-negative duration in milliseconds to `minutes:seconds`, preserving a two-digit seconds field.

```kotlin
fun formatDuration(milliseconds: Long): String {
    val totalSeconds = (milliseconds.coerceAtLeast(0L)) / 1000L
    val minutes = totalSeconds / 60
    val seconds = totalSeconds % 60
    return "%d:%02d".format(minutes, seconds)
}
```

For `125000L`, the output is `2:05`. A production player should also handle unknown duration separately instead of displaying a misleading zero.

## Chapter recap

Media3 provides playback building blocks, but the app still needs clear state handling and lifecycle ownership. Release foreground players, use a service for background playback, respond to audio focus, and provide accessible controls and useful errors.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
