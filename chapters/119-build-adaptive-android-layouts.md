# Chapter 119 - Build Adaptive Android Layouts

An adaptive app rearranges its content to fit the space it actually receives. A phone in portrait, a tablet in split screen, and a foldable opened flat can all run the same app with very different window sizes. Build around the current window, not a device label such as “tablet.”

## Use window size classes

Window size classes group the available width and height into compact, medium, or expanded ranges. They help decide whether to show a single-pane layout, a navigation rail, or multiple content panes. The class can change while the app is running, such as when a person resizes a window or rotates a device.

With Material 3 Compose libraries, a simplified width-based decision can look like this:

```kotlin
@Composable
fun AdaptiveCatalog(windowSizeClass: WindowWidthSizeClass) {
    when (windowSizeClass) {
        WindowWidthSizeClass.Compact -> CatalogPhoneLayout()
        WindowWidthSizeClass.Medium -> CatalogRailLayout()
        WindowWidthSizeClass.Expanded -> CatalogListAndDetailLayout()
        else -> CatalogPhoneLayout()
    }
}
```

Use the actual current window metrics or the corresponding Material 3 adaptive APIs to obtain the class. Do not calculate layout from a hard-coded screen resolution. Keep the UI state, selected item, and navigation model outside the layout branches so resizing does not lose the user's place.

## Arrange panes based on space

On a narrow window, show one destination at a time. With more width, a list and detail pane can appear together. Preserve meaningful reading order and make selection visible in both layouts.

```kotlin
@Composable
fun CatalogContent(
    expanded: Boolean,
    selected: Product?,
    products: List<Product>,
    onSelect: (Product) -> Unit
) {
    if (expanded) {
        Row {
            ProductList(products, onSelect, Modifier.weight(1f))
            ProductDetail(selected, Modifier.weight(1.5f))
        }
    } else {
        if (selected == null) ProductList(products, onSelect)
        else ProductDetail(selected)
    }
}
```

The snippet shows the layout decision only. In a real screen, connect selection to navigation or state and define a clear back action for the narrow layout.

## Support foldables and separating hinges

A foldable can have a hinge or fold that separates the display into regions. For a tabletop posture, content may be placed above the fold while controls sit below it. For a book posture, a list and detail area may fit naturally on either side. Use window information from the AndroidX WindowManager library when posture-aware behavior is useful.

Do not put essential controls beneath a separating hinge. Provide a usable default layout when posture data is absent, delayed, or unsupported. Avoid relying on device-model checks because posture and available regions can vary by hardware and orientation.

## Handle resizing and multi-window

In split-screen or freeform windows, the app may have less space than expected. Recompute layout when window bounds change, allow content to scroll, and avoid forcing a fixed minimum width that makes the app unusable. Keep important actions available at compact widths. Test resizing while a screen is open, not only at launch.

For apps that manage their own window behavior, review the project’s activity and manifest configuration for resizability and orientation assumptions. Prefer flexible layouts over locking orientation for ordinary content screens.

## Adaptive design checklist

- Let content choose the breakpoint, not a particular phone model.
- Use flexible widths, weights, and scrolling instead of fixed pixel dimensions.
- Preserve screen state when changing between one pane and two panes.
- Make touch targets usable and keep navigation discoverable.
- Test compact, medium, and expanded bounds, including split-screen.
- Verify text scaling, landscape layout, and accessibility traversal order.
- Treat hinge and posture data as optional enhancements with a safe fallback.

## Questions with answers

1. **Why use the current window size instead of checking whether a device is a tablet?** A tablet can be in a narrow split-screen window, and a foldable can change size. Current bounds describe the space the app can really use.
2. **What is a useful expanded layout for a catalog?** Show the product list and selected product details side by side while retaining the selection.
3. **What happens to selection when the window becomes compact?** Preserve it in app state and show the selected detail as the current destination.
4. **Should an app require posture data to render?** No. Use posture information to improve placement, with a conventional layout as a fallback.
5. **What should be checked during a multi-window test?** Resize behavior, scrolling, visibility of core actions, state preservation, and layout at narrow and wide bounds.

## Solved exercises

1. **A two-pane screen becomes blank after the user narrows the app window.** Switch to a one-pane layout and render the selected detail, preserving selection in screen state.
2. **A developer uses a fixed 800 dp minimum width for every screen.** Remove the blanket minimum and use responsive arrangement, scrolling, and content-based breakpoints.
3. **A hinge cuts through a primary action.** Use the separating feature bounds to place content in the available regions, and keep a safe layout when the feature is not reported.
4. **The list resets when the device unfolds.** Hoist the selected item and relevant scroll state above the adaptive layout branches.

## Solved coding challenge: choose a layout from available width

Create a small policy function that can be unit tested without a device. The threshold values here are illustrative; use the design system's chosen breakpoints in a real app.

```kotlin
enum class CatalogLayout { SinglePane, ListDetail }

fun catalogLayoutForWidth(widthDp: Int): CatalogLayout =
    if (widthDp >= 840) CatalogLayout.ListDetail
    else CatalogLayout.SinglePane
```

For a width of `390`, the result is `SinglePane`. For a width of `1000`, it is `ListDetail`. The composable can then render the appropriate arrangement while keeping selected product state in its caller.

## Chapter recap

Adaptive UI responds to available window space and posture. Use current window size classes, preserve state across layout changes, support resizing and multi-window, and treat foldable features as enhancements rather than requirements.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
