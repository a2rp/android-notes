# Chapter 074 - Use Location Features with User Consent

Location can reveal sensitive routines and identity. Request it only when a feature needs it, explain the benefit, request the least precise access that works, and allow the app to continue when permission is denied.

## Approximate and precise location

Approximate location is often sufficient for nearby suggestions or a city-level weather view. Precise location may be needed for turn-by-turn navigation. Do not ask for precise access when approximate results are enough.

Permission can be granted, denied, limited, or later revoked. Recheck access when the feature runs instead of assuming an earlier decision is permanent.

## Request permission in context

Use the Activity Result permission APIs and show an explanation before the system prompt when the user needs context. If permission is denied, offer a manual location choice or explain which feature is unavailable. Avoid repeated prompts after a firm denial.

## Obtain a location asynchronously

A location provider offers current or last-known location. Last-known data may be old or missing. Current location can take time or fail indoors. Keep UI state explicit:

```kotlin
sealed interface LocationState {
    data object Idle : LocationState
    data object Loading : LocationState
    data class Available(val latitude: Double, val longitude: Double) : LocationState
    data object PermissionRequired : LocationState
    data class Error(val message: String) : LocationState
}
```

Run location access asynchronously, respect cancellation, and set a timeout. Avoid continuously tracking when a one-time fix is enough.

## Minimize retention and sharing

- Collect location only while the feature is active.
- Store coordinates only when the product truly requires it.
- Explain retention and sharing clearly.
- Remove location data when it is no longer needed or when the user deletes it.
- Do not include exact coordinates in analytics or logs unless justified and protected.

Background location needs a strong user-facing reason and follows additional platform rules. Prefer foreground-only access whenever possible.

## Questions with answers

1. **Which permission should a nearby city suggestion request?** Approximate location if that meets the feature need.
2. **Can an app assume permission stays granted forever?** No. It may be revoked or changed; check when needed.
3. **What is a risk of using only a last-known location?** It can be stale or unavailable.
4. **Should a one-time city lookup run continuous tracking?** No. Request a single location fix or use a less sensitive alternative.
5. **What should happen after denial?** Keep unrelated features usable and provide a reasonable alternative when possible.

## Solved exercises

1. **A local weather card needs only city-level accuracy.** Use approximate location or let the user choose a city.
2. **A navigation feature needs turn-by-turn precision while active.** Explain the need and request precise foreground access for that feature.
3. **The app logs latitude and longitude with every screen event.** Remove exact coordinates from routine analytics and collect only what is necessary.
4. **The permission was granted last month but now is absent.** Request it again in context and handle denial gracefully.

## Solved coding challenge: permission-aware location state

```kotlin
fun requestLocation() = viewModelScope.launch {
    if (!permissionChecker.hasLocationPermission()) {
        _state.value = LocationState.PermissionRequired
        return@launch
    }

    _state.value = LocationState.Loading
    try {
        val point = locationRepository.currentLocation()
        _state.value = point?.let {
            LocationState.Available(it.latitude, it.longitude)
        } ?: LocationState.Error("Could not determine your location.")
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        _state.value = LocationState.Error("Location is temporarily unavailable.")
    }
}
```

The repository should apply a timeout and request only the accuracy needed. The screen can show a city picker when permission is declined.

## Chapter recap

Location is sensitive. Ask in context, choose approximate or precise access based on actual need, track only as long as necessary, minimize stored data, and make denial a supported path.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
