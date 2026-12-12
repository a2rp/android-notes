# Chapter 120 - Measure Android Performance Regressions

Performance work begins with measurement. A screen that feels slow may be delayed by startup, database work, image decoding, layout, or network access. Macrobenchmark measures user-visible journeys from outside the app process, while Baseline Profiles help the runtime optimize important code paths earlier.

## Microbenchmark and macrobenchmark

A microbenchmark measures a small unit of work, such as a function or collection operation. A macrobenchmark measures a larger journey, such as launching the app, scrolling a feed, or opening a detail screen. Use macrobenchmarks for end-to-end behavior and microbenchmarks when investigating a specific operation.

Benchmarks should run on a physical device or a stable, controlled environment. Emulator load, thermal throttling, background work, and build variants can affect results. Compare repeated runs and focus on trends rather than treating one timing as proof.

## Create a repeatable journey

Define a user action sequence and measure the same sequence before and after a change. AndroidX Macrobenchmark tests usually live in a separate benchmark module and use the `MacrobenchmarkRule` API. The exact Gradle setup depends on the Android Gradle Plugin and library versions used by the project.

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule
    val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun coldStart() = benchmarkRule.measureRepeated(
        packageName = "com.example.studyapp",
        metrics = listOf(StartupTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

Use the package name and APIs appropriate to the app and benchmark library version. Keep test data stable. A benchmark that opens a different screen or downloads different data on every iteration cannot provide a useful comparison.

## Track user-facing metrics

Startup timing can separate time to initial display from time to fully drawn content. Frame timing and frame overrun help reveal jank during scrolling or animation. Record the scenario, device, build type, app state, and metric with every result so comparisons stay meaningful.

Avoid optimizing only a synthetic number. Confirm that the same interaction is actually better for users and that correctness, accessibility, and battery use remain acceptable.

## Add a Baseline Profile

A Baseline Profile lists important app code paths that should be compiled ahead of time for users. A profile generator runs representative journeys in a profileable build and records methods reached. The generated profile must be included in the app's build as configured by the project's Android Gradle Plugin and profile installer setup.

Choose journeys that reflect frequent, important use: cold launch, opening the home screen, and navigating to a common feature. Regenerate profiles when major flows or packages change. A profile cannot repair slow network calls, excessive disk work, or poor algorithms, so continue measuring the real bottleneck.

## Use a performance regression workflow

1. Choose one user journey and its metric.
2. Run the benchmark several times on a controlled device.
3. Save the baseline results and environment details.
4. Change one likely bottleneck.
5. Run the same benchmark and compare distributions.
6. Keep the change only when the improvement is repeatable and no other quality regresses.

## Questions with answers

1. **When is a macrobenchmark useful?** When measuring a user-visible flow across app startup, navigation, rendering, or scrolling.
2. **What does a Baseline Profile do?** It identifies important code paths for earlier runtime compilation; it does not fix every source of latency.
3. **Why repeat benchmark iterations?** Individual measurements vary due to device state, scheduling, and thermal conditions.
4. **Why record the device and build variant?** Results are only comparable when the measurement conditions are understood.
5. **Should a benchmark be the sole release quality gate?** It can provide a useful signal, but must be combined with correctness tests and interpreted with noise and device variation in mind.

## Solved exercises

1. **A developer times a function once on an idle emulator and claims a 40 percent improvement.** Repeat a representative benchmark on a controlled device, compare multiple iterations, and confirm the same build and scenario.
2. **The app's startup benchmark improved, but users still wait on the home screen for a network response.** Measure time to fully drawn content and network-dependent state separately. Improve loading behavior or data strategy as needed.
3. **A profile was generated before the navigation flow was redesigned.** Regenerate it using the current important user journeys and verify that the profile is included in the release build.
4. **A team optimizes an isolated sorting function while frame drops continue in a feed.** Benchmark scrolling and inspect frame metrics first, then target the actual rendering bottleneck.

## Solved coding challenge: compare startup results

Implement a small helper that reports the percentage change between old and new positive measurements. A negative result means the new measurement is faster.

```kotlin
fun percentChange(oldValue: Double, newValue: Double): Double {
    require(oldValue > 0.0) { "Old measurement must be positive" }
    require(newValue >= 0.0) { "New measurement cannot be negative" }
    return ((newValue - oldValue) / oldValue) * 100.0
}
```

For an old startup time of `1000.0` ms and a new time of `900.0` ms, the result is `-10.0`, meaning a 10 percent reduction. Apply this helper to aggregated measurements, not a single noisy sample.

## Chapter recap

Use repeatable macrobenchmarks for user journeys, microbenchmarks for focused operations, and Baseline Profiles for frequently used code paths. Record the environment, compare repeated results, and optimize the measured bottleneck.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
