# Chapter 083 - Improve Battery and Memory Use

Battery and memory efficiency improve app reliability and user experience. The best optimization is often doing less work, less often, and only while it is useful.

## Battery-friendly patterns

- Batch deferrable network work instead of waking the device repeatedly.
- Use WorkManager constraints for background sync.
- Avoid tight polling loops; prefer callbacks, Flow, or scheduled work.
- Stop location and sensor updates when the feature is no longer visible or active.
- Avoid continuous background services for work that can be deferred.
- Use efficient image sizes and avoid repeated decoding.

## Manage memory

Android may kill processes under memory pressure. Store durable app state in a database or saved state, not in a global in-memory variable.

Common memory leaks include retaining an Activity in a singleton, failing to unregister callbacks, or holding a large bitmap longer than needed. Use lifecycle-aware owners and release resources when their work ends.

```kotlin
class LocationViewModel(private val tracker: LocationTracker) : ViewModel() {
    fun startTracking() { tracker.start() }
    fun stopTracking() { tracker.stop() }

    override fun onCleared() {
        tracker.stop()
        super.onCleared()
    }
}
```

The actual tracking lifetime should match product behavior. If tracking should stop when the screen is no longer visible, observe that lifecycle rather than waiting until the ViewModel is cleared.

## Measure memory and battery behavior

Use profilers and system tools to inspect allocations, retained objects, background wakeups, and energy-heavy work. Reproduce realistic usage patterns: open screens, scroll, navigate away, and leave the device idle.

## Questions with answers

1. **Why avoid frequent polling?** It repeatedly wakes CPU and network hardware and wastes energy.
2. **Where should data survive process death?** In durable storage such as a database or file, with small restorable UI state saved appropriately.
3. **Name a common Activity leak.** A singleton retaining an Activity reference after it is destroyed.
4. **When should location updates stop?** When the user-facing feature no longer needs them, according to its intended lifecycle.
5. **Does a memory leak always crash immediately?** No. It can gradually increase memory pressure and cause later failures or process termination.

## Solved exercises

1. **A background job checks the server every 10 seconds all night.** Replace tight polling with scheduled, batched work or server-driven updates when appropriate.
2. **A singleton holds an Activity to show a dialog.** Remove that reference and communicate through lifecycle-aware state owned by the screen.
3. **A map screen keeps GPS running after navigation away.** Stop updates when the map feature leaves its active lifecycle.
4. **An app repeatedly loads full-size photos for thumbnails.** Decode or request appropriately sized images and cache them under a clear policy.

## Solved coding challenge: lifecycle-bound sensor subscription

```kotlin
class StepsViewModel(private val repository: StepsRepository) : ViewModel() {
    val steps: StateFlow<Int> = repository.steps
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), 0)
}
```

`WhileSubscribed` lets upstream work stop after collectors disappear for the configured grace period. The repository must also release sensor registrations when its upstream flow is cancelled.

## Chapter recap

Reduce unnecessary background activity, stop sensors and location when no longer needed, and avoid long-lived references to screens. Measure realistic sessions to identify excessive energy and memory use.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
