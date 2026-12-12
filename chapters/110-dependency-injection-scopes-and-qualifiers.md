# Chapter 110 - Apply Dependency Injection with Scopes and Qualifiers

Dependency injection supplies an object with the collaborators it needs instead of making it construct every dependency itself. Chapter 053 introduced the idea. This chapter applies it to Android object lifetimes, qualifiers, and tests.

## Constructor injection

```kotlin
class LessonRepository(
    private val api: LessonApi,
    private val dao: LessonDao
)

class LessonViewModel(
    private val repository: LessonRepository
) : ViewModel()
```

Constructor injection makes required dependencies explicit. A test can pass a fake repository, while the app can provide the real one.

## Manual dependency container

A small app can create shared dependencies in one application-level container:

```kotlin
class AppContainer(context: Context) {
    private val database = Room.databaseBuilder(
        context,
        StudyDatabase::class.java,
        "study.db"
    ).build()

    val lessonRepository: LessonRepository = LessonRepository(
        api = createLessonApi(),
        dao = database.lessonDao()
    )
}
```

Pass the application context, not an Activity context, to dependencies that outlive a screen. A DI framework can automate object graphs when the app grows, but does not replace understanding their ownership.

## Scopes and lifetimes

A scope says how long an instance is reused. Common lifetimes include:

- Application lifetime for a database or configured network client.
- Activity or navigation graph lifetime for screen-flow state.
- ViewModel lifetime for screen state and work.
- Short function lifetime for temporary values.

A long-lived singleton must not retain a shorter-lived Activity or View. Keep dependencies flowing from longer-lived objects to safe longer-lived collaborators, or create shorter-lived objects inside their owner.

## Qualifiers for same-type dependencies

If two values have the same type but different meaning, qualifiers distinguish them. For example, an app may have a production API and a test API, or separate dispatchers.

```kotlin
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class IoDispatcher

class FileRepository @Inject constructor(
    @IoDispatcher private val dispatcher: CoroutineDispatcher
)
```

Provide exactly one binding for the qualified dispatcher. Qualifiers prevent the DI graph from choosing an unintended value.

## Hilt ViewModel example

```kotlin
@HiltViewModel
class LessonsViewModel @Inject constructor(
    private val repository: LessonRepository
) : ViewModel()
```

The app must configure Hilt application and Activity integration, and provide bindings for the repository and its dependencies. Use framework scopes intentionally and avoid annotating every object as a singleton.

## Test injection

Tests should replace external dependencies with fakes. A constructor-injected ViewModel is easy to test directly. For integration tests using a DI framework, use its test bindings to replace network or storage modules.

## Questions with answers

1. **What is constructor injection?** Passing required dependencies through a constructor.
2. **Why does a database commonly have an application lifetime?** It is shared across screens and should not be recreated for each composable.
3. **Why should a singleton not retain an Activity?** The Activity can be destroyed, and the singleton can keep the old instance alive.
4. **What is a qualifier for?** Distinguishing dependencies with the same type but different roles.
5. **Does a DI framework make tests automatic?** No. Dependencies still need deliberate scopes and replaceable test bindings.

## Solved exercises

1. **A repository creates its own API client internally.** Inject the API client so the repository can be tested with a fake.
2. **Two `CoroutineDispatcher` bindings exist.** Qualify them, such as `@IoDispatcher` and `@DefaultDispatcher`.
3. **An application singleton stores a Fragment.** Remove that reference and keep screen objects within their lifecycle owner.
4. **A ViewModel test needs predictable data.** Construct it with a fake repository instead of a live database or API.

## Solved coding challenge: inject dispatchers

```kotlin
class ThumbnailRepository(
    private val ioDispatcher: CoroutineDispatcher,
    private val decoder: ImageDecoder
) {
    suspend fun decode(bytes: ByteArray): Thumbnail = withContext(ioDispatcher) {
        decoder.decode(bytes)
    }
}
```

Production can provide `Dispatchers.IO` and a real decoder. A test can provide a test dispatcher and fake decoder. The repository owns its threading policy, so callers can safely invoke it from the main thread.

## Chapter recap

Inject dependencies through constructors, match their scope to their lifetime, and use qualifiers for same-type roles. DI frameworks manage object graphs, while testability still depends on clear boundaries and replaceable collaborators.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
