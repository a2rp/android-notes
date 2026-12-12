# Chapter 067 - Run Background Work with WorkManager

Some tasks should finish even if the user leaves the screen or the app process is restarted. Examples include syncing a queued note, uploading a report, or refreshing data periodically. WorkManager schedules deferrable, persistent work with constraints and retry support.

## WorkManager versus a coroutine

A coroutine is suitable for work tied to a screen or process lifetime. If the process ends, that in-memory coroutine does not guarantee the task will resume. WorkManager stores scheduled work and can run it later when system conditions permit.

WorkManager is not an exact alarm. The operating system may delay work to preserve battery. Do not use it for immediate animation, continuous audio, or a task that must run at an exact second.

## Define a worker

```kotlin
class SyncWorker(
    appContext: Context,
    params: WorkerParameters
) : CoroutineWorker(appContext, params) {
    override suspend fun doWork(): Result {
        return try {
            syncRepository().syncPendingItems()
            Result.success()
        } catch (e: IOException) {
            Result.retry()
        } catch (e: Exception) {
            Result.failure()
        }
    }
}
```

In real code, inject dependencies through a configured worker factory rather than constructing a repository with a placeholder helper. Retry only recoverable errors and ensure a retry cannot duplicate a completed operation.

## Enqueue one-time work

```kotlin
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .build()

val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setConstraints(constraints)
    .build()

WorkManager.getInstance(context).enqueueUniqueWork(
    "pending-sync",
    ExistingWorkPolicy.KEEP,
    request
)
```

Unique work prevents accidental duplicate chains. `KEEP` preserves an existing unfinished request with the same unique name. Choose `REPLACE` or `APPEND` only when their behavior matches the feature.

## Pass small input values

```kotlin
val request = OneTimeWorkRequestBuilder<UploadWorker>()
    .setInputData(workDataOf("documentId" to 42))
    .build()
```

Work input/output data is intended for small values, not large files or secrets. Store file content in app storage and pass a stable identifier or URI with appropriate access.

## Observe progress and state

WorkManager exposes work state such as `ENQUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, and `CANCELLED`. Observe by unique work name or request ID to update a progress UI. Set progress from a `CoroutineWorker` with `setProgress()` when the user benefits from it.

## Periodic work

Use `PeriodicWorkRequest` for maintenance that may run at a flexible interval, such as periodic sync. The platform enforces a minimum interval and can delay execution. For urgent user-triggered actions, enqueue one-time work instead.

## Questions with answers

1. **When is WorkManager a good fit?** Persistent, deferrable work that should survive leaving a screen or process restart.
2. **Does it guarantee execution at an exact time?** No. It respects system scheduling and constraints.
3. **What is unique work for?** Avoiding duplicate scheduled operations with the same logical identity.
4. **Where should large upload data be stored?** In a file or other durable storage, with only a reference passed to the worker.
5. **Should every exception produce `Result.retry()`?** No. Retry transient failures; mark unrecoverable failures failed.

## Solved exercises

1. **A user taps “sync now,” and sync should survive app exit.** Enqueue unique one-time work.
2. **A report upload requires network.** Add a connected-network constraint.
3. **A daily cleanup can run at a flexible time.** Periodic work is appropriate.
4. **A worker is already queued and a second request arrives.** Use unique work and a policy such as `KEEP` when duplicate syncing is undesirable.

## Solved coding challenge: constrained upload

```kotlin
fun enqueueUpload(context: Context, reportId: String) {
    val request = OneTimeWorkRequestBuilder<UploadReportWorker>()
        .setInputData(workDataOf("reportId" to reportId))
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()
        )
        .build()

    WorkManager.getInstance(context).enqueueUniqueWork(
        "upload-$reportId",
        ExistingWorkPolicy.KEEP,
        request
    )
}
```

The worker loads the report by ID, uploads it, and returns success only when the server confirms completion. If a temporary connection error occurs, it can request a retry. The upload endpoint should support duplicate-safe behavior.

## Chapter recap

Use WorkManager for durable, deferrable jobs. Define constraints, use unique work to control duplicates, pass small identifiers, observe job state, and choose retry behavior based on whether an error is temporary.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
