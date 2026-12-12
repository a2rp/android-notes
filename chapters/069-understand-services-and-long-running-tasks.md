# Chapter 069 - Understand Services and Long Running Tasks

A service is an Android component for work that does not directly provide a screen. It is not automatically a background thread: service callbacks normally run on the app's main thread unless work is moved elsewhere.

## Service types

- **Started service:** another component starts it to perform a task. It must manage when the work finishes and the service stops.
- **Bound service:** components bind to it to communicate while they are connected.
- **Foreground service:** performs work noticeable to the user and must show an ongoing notification. Use it only for an active, user-visible task such as navigation or an ongoing recording feature.

For work that can be delayed and should survive process death, prefer WorkManager. Services are for active component behavior, not a general substitute for background scheduling.

## Keep work off the main thread

Service callbacks do not make blocking work safe. Use coroutines or another concurrency mechanism, and stop work when it is no longer needed.

```kotlin
class SyncService : Service() {
    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        serviceScope.launch {
            try {
                performUserVisibleTask()
            } finally {
                stopSelf(startId)
            }
        }
        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onDestroy() {
        serviceScope.cancel()
        super.onDestroy()
    }
}
```

A real foreground service must call the required foreground notification APIs and declare the correct service type and permissions for its purpose. Platform rules restrict when services may start, so design around current system requirements and test on target versions. Do not use a foreground service to hide unrelated background work.

## Lifecycle and stop behavior

A started service can continue after its starter component is gone, so it needs explicit completion and cancellation handling. A bound service generally lives while clients remain bound. Avoid leaking a `ServiceConnection` or retaining an Activity reference.

For user-cancellable work, expose a clear stop action and make operations cooperative. Clean up resources in lifecycle callbacks.

## Decision guide

- Immediate short work while a screen is visible: coroutine in a ViewModel or lifecycle scope.
- Deferrable work that should persist: WorkManager.
- Ongoing, user-noticeable activity that must continue now: foreground service, when allowed.
- Communication with another component while connected: bound service.

## Questions with answers

1. **Does a service automatically use a worker thread?** No. Move lengthy or blocking work off the main thread.
2. **When should WorkManager be preferred?** For deferrable work that should be scheduled reliably after the app leaves the screen or process.
3. **What does a foreground service require?** An ongoing user-visible notification and correct declarations for its service purpose.
4. **Should a service keep an Activity reference?** No. Activities can be destroyed and retained references can leak them.
5. **When does a bound service commonly remain active?** While clients are bound, subject to its implementation and other start state.

## Solved exercises

1. **Upload a queued backup sometime when a network is available.** Use WorkManager.
2. **A user is actively recording audio and expects it to continue while viewing another app.** A properly declared foreground service may fit, with a visible notification and current platform requirements followed.
3. **A screen needs a quick database query.** Use a repository call from a ViewModel coroutine, not a service.
4. **A long-running service blocks while parsing a large file.** Move the parsing to an appropriate background dispatcher and provide cancellation/progress if needed.

## Solved coding challenge: cancellable active task

```kotlin
class ActiveTaskService : Service() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    private var job: Job? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        job = scope.launch {
            try {
                runTask { ensureActive() }
            } finally {
                stopSelf(startId)
            }
        }
        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onDestroy() {
        job?.cancel()
        scope.cancel()
        super.onDestroy()
    }
}
```

`runTask` should periodically check cancellation and release resources. If this represents user-noticeable ongoing work, add a proper foreground notification and required declarations; otherwise choose a more suitable background API.

## Chapter recap

Services are components, not threads. Choose them only for component work that needs their lifecycle. Use WorkManager for deferrable persistent jobs, foreground services for allowed user-noticeable ongoing tasks, and lifecycle scopes for screen-bound work.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
