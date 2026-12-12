# Chapter 078 - Test ViewModels and Repositories

A repository test checks how the data layer coordinates sources. A ViewModel test checks how user actions and repository results become UI state. Both should use controlled fake dependencies so the tests do not depend on a real server or database.

## Create a fake repository

```kotlin
interface LessonRepository {
    suspend fun load(): List<Lesson>
}

class FakeLessonRepository(var result: List<Lesson>) : LessonRepository {
    override suspend fun load() = result
}
```

A fake is a small working implementation with predictable behavior. It can record calls or return configured failures as needed.

## Test a ViewModel result

```kotlin
class LessonViewModel(private val repository: LessonRepository) : ViewModel() {
    private val _state = MutableStateFlow<LessonState>(LessonState.Loading)
    val state = _state.asStateFlow()

    fun load() = viewModelScope.launch {
        _state.value = LessonState.Content(repository.load())
    }
}
```

Use a coroutine test dispatcher and a test rule for `Dispatchers.Main` when the ViewModel uses `viewModelScope`. Advance or run the test scheduler until launched tasks complete, then assert the emitted state.

```kotlin
@Test
fun loadPublishesRepositoryLessons() = runTest {
    val expected = listOf(Lesson(1, "Basics"))
    val viewModel = LessonViewModel(FakeLessonRepository(expected))

    viewModel.load()
    advanceUntilIdle()

    assertEquals(LessonState.Content(expected), viewModel.state.value)
}
```

Exact setup APIs can vary by coroutine test library version. Keep the test dispatcher consistent with the test scheduler.

## Test failures

Configure a fake repository to throw or return a failure result. Verify the ViewModel presents a useful error state and that retry makes another request. Avoid asserting internal private fields; assert the public state or visible behavior.

## Test repository mapping

A repository can be tested with a fake API and in-memory DAO. Check that remote DTOs map to local/domain models correctly, and that expected cache updates happen. For SQL query correctness, a Room in-memory database test is more meaningful than a mock DAO.

## Questions with answers

1. **Why use fake dependencies?** To control results and keep tests deterministic.
2. **What should a ViewModel test assert?** Observable UI state after an action or result.
3. **Why must test dispatchers share a scheduler?** So launched coroutine work advances predictably with the test.
4. **How can repository mapping be verified?** Provide a known fake API response and assert the mapped result and persistence behavior.
5. **Should tests depend on private implementation fields?** Usually no; assert behavior exposed to callers.

## Solved exercises

1. **A ViewModel has a retry action.** Configure a fake to fail once and succeed next, call retry twice, then assert success state and call count.
2. **Repository converts minutes to a label.** Return a DTO with 15 minutes and assert the resulting label is `15 minutes`.
3. **A test hangs after launching a ViewModel coroutine.** Run or advance the test scheduler and ensure main dispatcher is replaced with a test dispatcher.
4. **A real server is flaky in CI.** Replace it with a fake API for unit tests; keep network integration tests separate.

## Solved coding challenge: failure then retry

```kotlin
class RetryFakeRepository : LessonRepository {
    var calls = 0
    override suspend fun load(): List<Lesson> {
        calls++
        if (calls == 1) error("temporary failure")
        return listOf(Lesson(2, "Testing"))
    }
}

@Test
fun retryCanRecoverFromFailure() = runTest {
    val repository = RetryFakeRepository()
    val viewModel = LessonViewModel(repository)

    viewModel.load()
    advanceUntilIdle()
    assertTrue(viewModel.state.value is LessonState.Error)

    viewModel.load()
    advanceUntilIdle()
    assertEquals("Testing", (viewModel.state.value as LessonState.Content).items.first().title)
    assertEquals(2, repository.calls)
}
```

The ViewModel must map thrown errors to `LessonState.Error` for the first assertion. A production repository may represent expected failures as a result type instead of throwing.

## Chapter recap

Fake repositories and APIs make tests repeatable. Verify UI state from the outside, control coroutine scheduling, and use in-memory databases when actual query behavior matters.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
