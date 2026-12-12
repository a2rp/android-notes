# Chapter 080 - Use Instrumentation and UI Tests

A local unit test runs on the development machine and is best for pure logic. An instrumentation test runs on an Android device or emulator and can exercise framework behavior, Activities, permissions, and integrated screens.

## What to test on a device

Use instrumentation when behavior depends on Android runtime components, real navigation setup, system UI, database integration, or device configuration. Keep the suite focused because device tests are slower and can be more sensitive to environment differences.

## Basic Activity test

```kotlin
@RunWith(AndroidJUnit4::class)
class MainActivityTest {
    @get:Rule
    val composeRule = createAndroidComposeRule<MainActivity>()

    @Test
    fun homeTitleAppears() {
        composeRule.onNodeWithText("Study Tracker").assertIsDisplayed()
    }
}
```

A Compose rule can launch an Activity and interact with its UI. A View-based project can use the corresponding Activity and Espresso APIs.

## Use test doubles and test data

Instrumented does not mean every external service should be real. Replace network services with fakes where possible, seed predictable local data, and reset state between tests. This keeps tests repeatable and prevents account or internet dependencies.

## Permissions and system dialogs

Permission tests can use a test rule or grant/revoke permissions before launch, depending on the behavior being checked. Test both allowed and denied paths. Avoid relying on brittle system-dialog coordinates; prefer supported permission tooling and stable semantics.

## Manage device state

Set locale, orientation, and other relevant configuration intentionally. Do not let one test's database or preferences affect the next. Use unique test data or clear the test database between runs.

## Questions with answers

1. **Where does an instrumentation test run?** On an Android device or emulator.
2. **Which tests are faster, unit or device instrumentation tests?** Usually unit tests because they run on the local JVM without launching Android components.
3. **Should device tests call a production backend?** Prefer a fake or controlled test backend for stable and safe runs.
4. **Why test permission denial?** It verifies the app can explain limitations and remain stable when access is refused.
5. **How can tests avoid leaking state?** Seed and clear local data, isolate preferences, and reset device configuration.

## Solved exercises

1. **A navigation test depends on a real account service.** Replace the service with a controlled fake or use a dedicated test backend.
2. **A test passes alone but fails after another test.** Look for shared database, preferences, or device-state leakage and reset it.
3. **An Activity's initial screen must be checked.** Launch the Activity with an instrumentation rule and assert visible semantics.
4. **A location permission feature only tests grant.** Add denial and revoked-permission scenarios.

## Solved coding challenge: verify empty and populated states

```kotlin
@RunWith(AndroidJUnit4::class)
class TaskListInstrumentedTest {
    @get:Rule
    val composeRule = createAndroidComposeRule<MainActivity>()

    @Test
    fun emptyTasksShowEmptyMessage() {
        composeRule.onNodeWithText("No tasks yet").assertIsDisplayed()
    }

    @Test
    fun seededTaskAppears() {
        composeRule.activity.runOnUiThread {
            composeRule.activity.testTaskStore.insert(Task("Review notes"))
        }
        composeRule.waitForIdle()
        composeRule.onNodeWithText("Review notes").assertIsDisplayed()
    }
}
```

A real project should seed test state before launching the screen, such as through a test dependency injection setup. The example illustrates the two observable states and must avoid mutating production persistence.

## Chapter recap

Instrumentation tests validate integrated Android behavior on a device. Keep test data isolated, avoid live external services, verify permission paths, and reserve slower device tests for behaviors that need the Android runtime.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
