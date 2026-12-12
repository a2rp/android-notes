# Chapter 103 - Test Coroutines and Flows Deterministically

Coroutine tests should control virtual time and avoid real delays, threads, networks, and clocks. A deterministic test finishes quickly and behaves the same on every run.

## Use `runTest`

`runTest` provides a test coroutine scope and scheduler. Delays can advance instantly when the test tells the scheduler to move forward.

```kotlin
@Test
fun delayedValueIsEmitted() = runTest {
    val values = mutableListOf<Int>()
    val job = launch {
        flow {
            emit(1)
            delay(1_000)
            emit(2)
        }.toList(values)
    }

    runCurrent()
    assertEquals(listOf(1), values)
    advanceTimeBy(1_000)
    advanceUntilIdle()
    job.join()
    assertEquals(listOf(1, 2), values)
}
```

Virtual time moves without waiting one real second. Exact scheduler APIs depend on the coroutine testing library version configured by the project.

## Replace Main dispatcher

A ViewModel using `viewModelScope` requires a Main dispatcher. In local unit tests, install a test dispatcher and restore the original dispatcher afterward.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    val dispatcher: TestDispatcher = StandardTestDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) {
        Dispatchers.setMain(dispatcher)
    }

    override fun finished(description: Description) {
        Dispatchers.resetMain()
    }
}
```

Use the same scheduler for test dispatchers involved in one test. Otherwise, advancing one scheduler may not advance work on another.

## Collect StateFlow

StateFlow always has a current value. Assert that value after the test scheduler has run the ViewModel job.

```kotlin
@Test
fun loadingChangesToContent() = runTest {
    val viewModel = ExampleViewModel(FakeRepository())
    viewModel.load()
    advanceUntilIdle()
    assertEquals(UiState.Content("Ready"), viewModel.state.value)
}
```

For a flow whose values over time matter, start collecting in the test scope and cancel the collector when done. Be aware that a never-ending Flow will keep the test active unless its collection job is cancelled.

## Test debounce and timeout behavior

A debounced search should not emit before the debounce duration. Advance virtual time to just before and then beyond the duration. Test cancellation by sending a second query and confirming the stale request is cancelled or ignored.

## Avoid testing implementation timing

Do not assert that work completes in a certain wall-clock number of milliseconds. Assert the state transition or emitted values. Do not use `Thread.sleep()`; it slows tests and creates race conditions.

## Questions with answers

1. **Why use virtual time?** It makes delay-based coroutine behavior fast and deterministic.
2. **What does `advanceUntilIdle()` do?** Runs scheduled tasks until no pending tasks remain, subject to the scheduler's behavior.
3. **Why should test dispatchers share one scheduler?** So one test clock controls the coroutines under test consistently.
4. **How do you avoid hanging while collecting an infinite Flow?** Collect in a cancellable test coroutine and cancel/join the collection job.
5. **Should a test use `Thread.sleep()` to wait for a coroutine?** No. Advance the test scheduler and assert observable outcomes.

## Solved exercises

1. **A function delays 500 ms before returning.** Use `runTest`, call it, then advance time rather than waiting in real time.
2. **A ViewModel test fails because Main is missing.** Set `Dispatchers.Main` to a test dispatcher in a rule and reset it after the test.
3. **A Flow collection test never ends.** Store its job and cancel it when the expected values have been asserted.
4. **A search debounces for 300 ms.** Advance by 299 ms and verify no request, then advance by 1 ms and verify it begins.

## Solved coding challenge: test debounce

```kotlin
@Test
fun queryEmitsOnlyLatestValueAfterDebounce() = runTest {
    val query = MutableStateFlow("")
    val emitted = mutableListOf<String>()
    val job = launch {
        query.debounce(300)
            .filter { it.isNotBlank() }
            .toList(emitted)
    }

    runCurrent()
    query.value = "a"
    advanceTimeBy(200)
    query.value = "android"
    advanceTimeBy(299)
    runCurrent()
    assertTrue(emitted.isEmpty())

    advanceTimeBy(1)
    runCurrent()
    assertEquals(listOf("android"), emitted)
    job.cancelAndJoin()
}
```

The second query arrives before the first debounce window ends, so `a` is skipped. After the new value remains unchanged for 300 ms, `android` is emitted. The test cancels collection because StateFlow never completes.

## Chapter recap

Use `runTest`, a shared test scheduler, and a test Main dispatcher. Assert emissions or state instead of wall-clock timing, and cancel collectors for infinite streams.


## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
