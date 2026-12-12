# Chapter 136 - Build for Android Automotive

Android Automotive OS runs directly in a vehicle's infotainment system. In-car use has safety constraints that ordinary phone and tablet apps do not. Design for brief interactions, minimal visual attention, and the rules of the vehicle platform.

## Understand the Android car ecosystem

Android Automotive OS is built into the vehicle. Android Auto projects a compatible phone experience onto a car display. The same app may support one environment, both, or neither. Choose the supported platform and its app category before designing screens because allowed features and templates differ.

For supported categories such as media or messaging, use the platform's car app libraries and templates. These provide familiar controls and help enforce distraction-aware interaction patterns. Do not assume a standard mobile Activity can be copied onto a dashboard display.

## Keep driving interactions brief

While driving, prioritize voice, concise content, and simple actions. Avoid long forms, dense reading, animations that distract, or flows that require many taps. Some features may be available only while parked. Follow the platform's driving-state restrictions and provide a clear parked-only explanation when needed.

Do not use the driver's attention as a general permission to show unrestricted app UI. Vehicle manufacturers and platform policies can impose additional limits.

## Use templates and car-specific APIs

The Android for Cars App Library provides templates and navigation structures for supported categories. A media browsing screen should use the appropriate media session and browse model. A navigation app should use the supported navigation surfaces and provide concise maneuver information.

```kotlin
// Illustrative model only. Actual car app template APIs depend on the
// selected Android for Cars App Library version and app category.
data class CarMediaItem(
    val title: String,
    val subtitle: String,
    val playable: Boolean
)
```

Treat this as an app-domain model, not a rendered car screen. Build presentation through the supported car templates for the selected platform and test the actual host behavior.

## Handle vehicle state and connectivity

The car may have limited connectivity, different audio routing, and a lifecycle managed by the vehicle. Handle reconnection, audio focus, and host recreation. Avoid assuming a phone is present or that a network request will complete during a short interaction.

## Test with safety in mind

Use the appropriate automotive emulator or a supported vehicle environment. Validate parked and driving restrictions, voice flows, focus, readability, and host lifecycle behavior. Never test distracting interactions while driving a real vehicle. Follow platform distribution and vehicle-specific validation requirements.

## Questions with answers

1. **Is Android Automotive the same as Android Auto?** No. Automotive OS runs in the vehicle; Android Auto projects a compatible phone experience onto the vehicle display.
2. **Why use car app templates?** They provide familiar, category-specific UI patterns and help meet distraction-aware constraints.
3. **Should complex forms be available while driving?** No. Defer complex entry until parked or use a brief supported alternative.
4. **Can a regular phone Activity always be shown in the car?** No. Only supported app categories and surfaces should be used according to platform requirements.
5. **How should an app test driving restrictions?** Use the supported emulator or test environment and verify both parked and driving states without interacting while driving a real car.

## Solved exercises

1. **A media app adds a long article screen to the in-car UI.** Replace it with supported media browsing and playback controls, and defer reading to a parked or phone context.
2. **A setup form needs ten fields while the vehicle is moving.** Make the flow parked-only or complete setup outside the driving interaction.
3. **An app assumes that a phone is connected to the vehicle.** Handle the vehicle-hosted environment independently and show a useful offline or unavailable state.
4. **A developer tests taps while driving on a public road.** Stop the test and use an automotive emulator or a safely parked, approved test setup.

## Solved coding challenge: classify an interaction by driving state

Allow a complex action only when parked. Keep the decision explicit and easy to unit test.

```kotlin
enum class VehicleState { Parked, Moving, Unknown }

fun canStartDetailedSetup(state: VehicleState): Boolean =
    state == VehicleState.Parked
```

Unknown state is treated conservatively. Production behavior must use the state and policies provided by the supported automotive platform rather than guessing from location or speed.

## Chapter recap

Automotive apps must fit their supported car environment and minimize driver distraction. Use category-appropriate car libraries and templates, defer complex tasks until parked, handle vehicle lifecycle and connectivity, and test only in safe environments.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
