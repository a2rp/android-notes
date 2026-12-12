# Chapter 114 - Synchronize Offline Changes and Resolve Conflicts

When users edit data offline, the app must later reconcile local changes with the server. A sync system needs to know which operations are pending, whether they succeeded, and what to do if the same record changed elsewhere.

## Keep an outbox of pending operations

An outbox stores user changes locally until the app can deliver them. Each operation can include a stable operation ID, entity ID, payload, creation time, retry count, and status.

```kotlin
@Entity(tableName = "pending_operations")
data class PendingOperation(
    @PrimaryKey val operationId: String,
    val recordId: String,
    val payload: String,
    val createdAtMillis: Long,
    val attemptCount: Int = 0
)
```

A local write and its outbox entry should be committed in the same database transaction. This prevents the app from saving a visible change without recording that it needs synchronization.

## Make retries duplicate-safe

A request can reach the server successfully even if the response is lost. Retrying may duplicate a create or payment unless the server recognizes an idempotency key. Use a stable operation ID and have the server process repeated requests as the same operation when the API supports it.

Use bounded exponential backoff for temporary failures. Do not retry validation errors forever. WorkManager can drain the durable outbox when network conditions allow.

## Conflict resolution strategies

Possible policies include:

- **Server wins:** replace local value with authoritative server state.
- **Client wins:** overwrite server value, only when product rules allow it.
- **Field merge:** combine independent field changes.
- **Manual resolution:** ask the user when both edits matter.
- **Version check:** send an expected version and reject stale updates for explicit resolution.

“Last write wins” based on device clocks can be unreliable because clocks differ. Use server versions, timestamps assigned by a trusted service, or domain-specific merge rules.

## Deletes and tombstones

If a record is deleted offline, deleting it immediately from the local database may remove the information needed to tell the server. A tombstone records that the item was deleted and should be synchronized. Remove the tombstone after confirmation according to retention policy.

## Questions with answers

1. **What is an outbox?** A durable local queue of operations waiting to sync.
2. **Why use an idempotency key?** It lets a server recognize retries as the same logical operation and prevent duplicate effects.
3. **Why can device-clock last-write-wins be unsafe?** Device clocks may be skewed or changed.
4. **What is a tombstone?** A retained deletion marker that can be sent to the server during synchronization.
5. **Should every sync failure retry forever?** No. Retry transient failures with limits and surface permanent conflicts or validation errors.

## Solved exercises

1. **A task is saved locally but is never uploaded after the app closes.** Record the pending operation durably in an outbox and schedule draining work.
2. **A create request timed out, then retry created a duplicate.** Use a stable idempotency key supported by the server and reconcile the response.
3. **A server rejects an update because its version is stale.** Fetch the current record and apply the product's merge or user-resolution policy.
4. **An offline delete disappears locally before sync.** Keep a tombstone or pending delete record until the server confirms it.

## Solved coding challenge: model a pending update

```kotlin
@Entity(tableName = "pending_updates")
data class PendingUpdate(
    @PrimaryKey val operationId: String,
    val taskId: Long,
    val newTitle: String,
    val baseVersion: Long,
    val attemptCount: Int = 0
)

data class VersionedTask(val id: Long, val title: String, val version: Long)

suspend fun updateTitleOfflineFirst(task: VersionedTask, title: String) = database.withTransaction {
    taskDao.update(task.copy(title = title))
    outboxDao.insert(
        PendingUpdate(
            operationId = UUID.randomUUID().toString(),
            taskId = task.id,
            newTitle = title,
            baseVersion = task.version
        )
    )
}
```

The transaction updates the local view and records the outgoing change together. A worker can submit `operationId` and `baseVersion`, then remove the outbox row after confirmed success or mark a conflict for resolution.

## Chapter recap

Reliable sync needs a durable outbox, duplicate-safe retries, a clear conflict policy, and deletion markers when needed. Keep local writes atomic with queued work and let domain rules determine how edits are merged.



## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
