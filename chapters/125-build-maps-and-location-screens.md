# Chapter 125 - Build Maps and Location Screens

A map screen combines a map view, geographic data, and controls that help a person understand places. Location can improve the experience, but a map should remain useful when permission is denied or the device has no recent location.

## Separate map display from location access

Displaying a map does not automatically require the app to know the user's location. A map can show saved places, search results, or a manually selected area without location permission. Request location only after the person chooses a feature that needs it, such as “Show my location.”

Prefer approximate location when precise positioning is unnecessary. Explain the purpose and let the user continue with a manual map area or search when access is denied.

## Model coordinates and places

Represent a place with a stable identifier, a readable name, and latitude and longitude. Validate coordinates before passing them to a map. Latitude ranges from -90 to 90 and longitude from -180 to 180.

```kotlin
data class MapPlace(
    val id: String,
    val name: String,
    val latitude: Double,
    val longitude: Double
) {
    fun hasValidCoordinates(): Boolean =
        latitude in -90.0..90.0 && longitude in -180.0..180.0
}
```

Do not use a list position as a place identifier. Stable IDs let the UI preserve marker selection when the result list changes.

## Display map markers

Map SDKs generally provide a map composable or view, a camera state, and marker elements. The following example uses a Compose-style map API. Add the selected map SDK and its configuration to the app before using these types.

```kotlin
@Composable
fun PlaceMap(places: List<MapPlace>, onSelect: (String) -> Unit) {
    val validPlaces = places.filter { it.hasValidCoordinates() }

    GoogleMap {
        validPlaces.forEach { place ->
            Marker(
                state = MarkerState(
                    position = LatLng(place.latitude, place.longitude)
                ),
                title = place.name,
                onClick = {
                    onSelect(place.id)
                    true
                }
            )
        }
    }
}
```

The exact API can vary with map SDK versions. Keep place selection in screen state and make the selected place visible in an accessible list or detail card as well as on the map.

## Handle permission and location state

Request location permission only when the user invokes a location-dependent action. Model states such as permission not requested, denied, approximate access, precise access, and location unavailable. Do not show a “current location” control that silently does nothing after denial.

Location readings can be stale or inaccurate. Show uncertainty where relevant, avoid treating a coordinate as a verified address, and never use location alone as strong identity verification. Stop location updates when no longer needed.

## Design for accessibility and network changes

Markers can be difficult to target with assistive technology or on small screens. Pair the map with a semantic list of places, labeled controls, and a way to select a result without tapping a marker. Provide loading, empty, and error states. Map tiles may require network access, so explain and handle unavailable tiles.

## Questions with answers

1. **Does showing saved places on a map require current location permission?** No. Current location is a separate capability and should be requested only when needed.
2. **When is approximate location enough?** When a broad nearby area is sufficient and street-level precision is not needed.
3. **What coordinate ranges are valid?** Latitude is -90 through 90 degrees; longitude is -180 through 180 degrees.
4. **Why also provide a place list?** Lists improve accessibility, selection precision, and usability when markers are crowded.
5. **Should a coordinate be treated as a confirmed address?** No. Coordinates and location readings can be inaccurate and need appropriate interpretation.

## Solved exercises

1. **A map page asks for precise location on first launch even though it shows saved stores.** Remove that early request. Show saved stores first and ask for location only when the user taps a location-based action.
2. **A marker disappears when a nearby result is inserted before it in the list.** Key markers and selection by stable place ID rather than the list index.
3. **Location permission denial leaves a blank page.** Keep search and saved-place browsing available, and explain which optional feature needs location.
4. **A map-only interface cannot be used with a screen reader.** Add an accessible list of places and labeled controls that provide the same information and actions.

## Solved coding challenge: choose the nearest place

For a beginner exercise, use the Haversine formula to rank valid coordinates by approximate great-circle distance. Earth's mean radius is approximated as 6,371 km.

```kotlin
fun distanceKm(a: MapPlace, b: MapPlace): Double {
    require(a.hasValidCoordinates() && b.hasValidCoordinates())
    val lat1 = Math.toRadians(a.latitude)
    val lat2 = Math.toRadians(b.latitude)
    val dLat = lat2 - lat1
    val dLon = Math.toRadians(b.longitude - a.longitude)
    val h = kotlin.math.sin(dLat / 2).let { it * it } +
        kotlin.math.cos(lat1) * kotlin.math.cos(lat2) *
        kotlin.math.sin(dLon / 2).let { it * it }
    return 6371.0 * 2 * kotlin.math.asin(kotlin.math.sqrt(h))
}
```

Use `places.filter { it.hasValidCoordinates() }.minByOrNull { distanceKm(user, it) }` to find the nearest candidate. This is a straight-line approximation and does not account for roads, barriers, or travel time.

## Chapter recap

Map screens can display places independently from device location. Validate coordinates, request location in context, provide accessible list alternatives, handle permission and network states, and explain that location measurements are approximate.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
