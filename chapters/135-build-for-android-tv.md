# Chapter 135 - Build Apps for Android TV

Android TV apps are used from a distance with a remote control. Interfaces need clear focus, readable text, simple navigation, and actions that work with a directional pad. A layout designed for touch alone will not automatically work well on a television.

## Design for a remote and viewing distance

Use large, legible text and strong visual hierarchy. Keep important content away from screen edges, where overscan may affect some displays. Make focus movement visible and predictable. A person should be able to navigate the entire interface using left, right, up, down, and select.

Avoid small touch targets, hover-only interactions, and long text entry. Search can use a TV-friendly keyboard, voice input when supported, or a companion-device flow.

## Make focus and navigation explicit

Compose focus behavior should be tested with directional navigation. Group related controls, define useful focus order where automatic traversal is ambiguous, and make the currently focused item obvious. After returning from a detail screen, restore focus to the item that opened it.

```kotlin
@Composable
fun TvEpisodeCard(title: String, onOpen: () -> Unit) {
    Card(
        onClick = onOpen,
        modifier = Modifier.width(240.dp)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(title, maxLines = 2)
            Text("Press select to open")
        }
    }
}
```

Use the appropriate TV design components available to the project. This example omits focus styling; production cards should visibly change elevation, scale, border, or color when focused and preserve contrast.

## Support media discovery and playback

Organize media into browsable categories, provide useful artwork and metadata, and make playback controls available from the remote. If playback continues outside the screen, use a media session and service design. Handle network loss and content restrictions with clear states.

Declare the app's supported device categories and launcher behavior as appropriate for distribution. Test that users can find and launch the app on the target TV environment.

## Test with a remote and varied display sizes

Use an emulator or physical TV device with a directional remote. Test every focus path, empty and error states, captions and audio controls, and return behavior. Review the screen at the target viewing distance and in both smaller and larger display sizes.

## Questions with answers

1. **What is the main input assumption for a TV app?** A directional remote with select and back actions.
2. **Why does focused state need to be obvious?** The user must know which item will activate when they press select.
3. **Should a TV app require touch to navigate?** No. Core tasks should work with remote navigation.
4. **What should happen after returning from a detail screen?** Restore a sensible focus position, usually the item that opened the detail.
5. **Why test at viewing distance?** Text and controls that look fine close up may be difficult to read from a couch.

## Solved exercises

1. **The focus disappears after a dialog closes.** Restore focus to the initiating control or a nearby predictable item.
2. **A carousel can move right but has no visible indication that it is focused.** Add clear focused styling and a position indicator when useful.
3. **A form requires entering many fields with a remote.** Reduce required input and use suitable pickers, presets, voice, or companion-device entry.
4. **The app's main action only responds to a touch gesture.** Expose it as a focusable control that activates with select.

## Solved coding challenge: move focus to the next enabled item

Given a list of focusable options, choose the next enabled index and wrap around. Return null if none are enabled.

```kotlin
fun nextEnabledIndex(enabled: List<Boolean>, current: Int): Int? {
    if (enabled.isEmpty()) return null
    for (step in 1..enabled.size) {
        val index = (current + step).mod(enabled.size)
        if (enabled[index]) return index
    }
    return null
}
```

For `[true, false, true]` at index `0`, the next enabled index is `2`. In a Compose UI, prefer the focus APIs and semantics rather than manually moving an integer when framework focus traversal is sufficient.

## Chapter recap

Android TV interfaces should work from a distance and entirely with a remote. Make focus visible, keep navigation predictable, minimize text entry, and test every path with directional input.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
