# Chapter 134 - Build Apps for Wear OS

Wear OS apps run on watches with small screens, short interaction windows, and limited battery. A good watch experience focuses on a few frequent tasks and avoids copying a phone interface onto a tiny display.

## Design for glanceable use

Use Wear OS design components and layouts that respect round screens. Keep primary actions easy to reach, use clear typography, and avoid long forms or dense navigation. Consider whether the feature belongs on the watch at all. A companion phone app can handle complex setup while the watch provides quick status or controls.

## Handle watch input

People may use touch, hardware buttons, voice, or a rotating side control. Make scrolling and navigation work with supported input methods. Do not make a gesture the only way to complete an important action. Use haptics sparingly and only when they reinforce meaningful feedback.

## Build focused Compose screens

Use the Compose for Wear OS libraries and components supported by the project. The following simplified composable illustrates a small glanceable screen:

```kotlin
@Composable
fun HydrationScreen(glasses: Int, onAddGlass: () -> Unit) {
    ScalingLazyColumn(
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        item { Text("Today") }
        item { Text("$glasses glasses") }
        item {
            Button(onClick = onAddGlass) {
                Text("Add")
            }
        }
    }
}
```

Wear OS APIs and component names depend on the Compose for Wear OS version configured by the app. Keep state in a ViewModel or repository when it must survive screen recreation.

## Use tiles and complications appropriately

A tile provides a glanceable surface outside the app, while a complication displays a small piece of data on a watch face. Keep these surfaces concise and refresh according to platform guidance. A tile or complication should link to a relevant screen and handle stale or unavailable data.

Never expose private account details on a public watch face without a clear user choice. Allow the user to control which data appears.

## Preserve battery and connectivity

Avoid frequent network polling and unnecessary sensor collection. Cache small useful summaries and handle the watch being disconnected from its phone or the internet. A watch feature should explain stale data rather than presenting it as current.

## Questions with answers

1. **What makes a good watch feature?** A frequent, focused action or glance that benefits from being available on the wrist.
2. **Should a phone screen be copied directly to a watch?** No. Rework the flow for a small screen and short interactions.
3. **What is a tile for?** A glanceable watch surface that can launch into a focused app flow.
4. **Why avoid frequent polling?** It can drain battery and may fail when connectivity is unavailable.
5. **What should happen when data is stale?** Show its age or a clear unavailable state rather than implying it is current.

## Solved exercises

1. **A watch screen requires typing a long address.** Move complex entry to the phone or offer a focused voice, preset, or selection flow.
2. **A complication shows a private balance by default.** Make private data opt-in and provide a privacy-conscious default.
3. **A tile refreshes continuously while the watch is idle.** Use an appropriate refresh strategy and cached data instead of continuous polling.
4. **A watch action works only through a swipe gesture.** Add an accessible button or another supported input path.

## Solved coding challenge: show a stale data label

Display a simple relative freshness message using an injected current time.

```kotlin
fun freshnessLabel(updatedAtMillis: Long, nowMillis: Long): String {
    val ageMinutes = ((nowMillis - updatedAtMillis).coerceAtLeast(0L)) / 60_000L
    return when {
        ageMinutes < 1 -> "Updated just now"
        ageMinutes == 1L -> "Updated 1 minute ago"
        else -> "Updated $ageMinutes minutes ago"
    }
}
```

Injecting the clock makes the function easy to test. A production interface should also account for clock changes and data that has never been synchronized.

## Chapter recap

Wear OS calls for short, glanceable, battery-aware experiences. Design for round screens and multiple inputs, use tiles and complications selectively, and make stale or private data states clear.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
