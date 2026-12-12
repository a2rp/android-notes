# Chapter 082 - Inspect Performance and App Startup

Performance affects how quickly an app opens, how smoothly it scrolls, and how reliably it responds. Measure before optimizing. A change that seems faster in a small example may not help the real app.

## Startup stages

Cold startup begins when the process is not already running. Warm and hot starts reuse more process state and are usually faster. A launch can feel slow when the app does expensive work before drawing its first frame.

Keep initial startup focused:

- Show a lightweight first screen quickly.
- Defer work that is not needed immediately.
- Avoid synchronous disk or network calls on the main thread.
- Initialize expensive components lazily where practical.
- Avoid blocking dependency initialization.

## Find jank and main-thread work

Jank is visible stutter when frames miss their expected time. Use Android Studio profilers and system traces to inspect CPU, memory, rendering, and main-thread activity. StrictMode in debug builds can help reveal accidental disk or network access on the main thread.

```kotlin
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(
        StrictMode.ThreadPolicy.Builder()
            .detectDiskReads()
            .detectDiskWrites()
            .detectNetwork()
            .penaltyLog()
            .build()
    )
}
```

Do not enable permissive policies in production to hide slow operations.

## Measure repeatably

Use a representative device or emulator, consistent build type, stable test data, and repeated runs. Compare distributions rather than relying on one measurement. Benchmark startup and critical interactions separately.

Baseline profiles can help the runtime optimize frequently used code paths earlier. They do not replace good architecture or measurement, and need to reflect real app journeys.

## Optimize common causes

- Reduce unnecessary recompositions by using stable inputs and focused state.
- Avoid decoding very large images synchronously on the UI thread.
- Paginate large data instead of loading everything at once.
- Keep database queries indexed and appropriately scoped.
- Reuse network clients and cache only when freshness rules permit.

## Questions with answers

1. **What is a cold start?** Launching when the app process is not already running.
2. **What should be done before optimizing?** Measure a real path to identify its bottleneck.
3. **What does jank mean?** Stutter caused by frames not being produced on time.
4. **Should startup fetch every screen's data?** No. Fetch only what is required to draw the first useful screen.
5. **Does a baseline profile fix inefficient algorithms?** No. It may improve execution of common code, but algorithmic and architectural issues still need fixing.

## Solved exercises

1. **A network request happens before the first frame.** Defer it or load asynchronously and render a useful loading state.
2. **Scrolling stutters while large images decode.** Load appropriately sized images asynchronously and profile again.
3. **An optimization improves one run but worsens another.** Repeat measurements under controlled conditions and compare distributions.
4. **StrictMode reports a disk read on Main.** Move the read to an I/O dispatcher or use an API designed for asynchronous access.

## Solved coding challenge: defer nonessential work

```kotlin
class HomeViewModel(private val repository: HomeRepository) : ViewModel() {
    private val _state = MutableStateFlow(HomeState())
    val state = _state.asStateFlow()

    init {
        loadVisibleHomeData()
    }

    fun loadRecommendationsLater() {
        viewModelScope.launch {
            val recommendations = repository.loadRecommendations()
            _state.update { it.copy(recommendations = recommendations) }
        }
    }

    private fun loadVisibleHomeData() {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            val summary = repository.loadSummary()
            _state.update { it.copy(isLoading = false, summary = summary) }
        }
    }
}
```

The initial operation loads only the summary needed for the home screen. Recommendations can be fetched when the relevant section is shown. Measure whether this improves the actual launch path.

## Chapter recap

Profile startup and interactions before changing code. Keep the first frame lightweight, identify main-thread work and jank, then optimize the measured bottleneck and benchmark again.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
