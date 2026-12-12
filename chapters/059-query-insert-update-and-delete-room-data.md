# Chapter 059 - Query, Insert, Update, and Delete Room Data

Room lets an app save structured records in a local SQLite database. CRUD means Create, Read, Update, and Delete. In Room, these operations are declared in a DAO and run away from the main thread.

## A small task table

```kotlin
@Entity(tableName = "tasks")
data class TaskEntity(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val isDone: Boolean = false
)
```

The generated `id` distinguishes records. A title alone is not a safe identifier because two tasks may share the same title.

## Create: insert records

```kotlin
@Dao
interface TaskDao {
    @Insert
    suspend fun insert(task: TaskEntity): Long

    @Insert
    suspend fun insertAll(tasks: List<TaskEntity>)
}
```

Example call from a coroutine:

```kotlin
val newId = taskDao.insert(TaskEntity(title = "Review Kotlin"))
```

`@Insert` returns the generated row ID when declared as `Long`. Room can also insert a list in one call.

## Read: query records

```kotlin
@Dao
interface TaskDao {
    @Query("SELECT * FROM tasks ORDER BY title ASC")
    fun observeAll(): Flow<List<TaskEntity>>

    @Query("SELECT * FROM tasks WHERE id = :taskId")
    suspend fun findById(taskId: Int): TaskEntity?

    @Query("SELECT * FROM tasks WHERE isDone = 0 ORDER BY id DESC")
    fun observeOpenTasks(): Flow<List<TaskEntity>>
}
```

Use `Flow` when a screen should react to database changes. Use a `suspend` one-shot query when the caller needs a single result. Named parameters such as `:taskId` pass values safely and clearly.

## Update: change stored records

```kotlin
@Update
suspend fun update(task: TaskEntity): Int

@Query("UPDATE tasks SET isDone = :done WHERE id = :taskId")
suspend fun setDone(taskId: Int, done: Boolean): Int
```

The affected-row count is useful: `0` means no matching row, while `1` means a row changed. To mark a task complete:

```kotlin
taskDao.setDone(taskId = 3, done = true)
```

## Delete: remove records

```kotlin
@Delete
suspend fun delete(task: TaskEntity): Int

@Query("DELETE FROM tasks WHERE id = :taskId")
suspend fun deleteById(taskId: Int): Int

@Query("DELETE FROM tasks WHERE isDone = 1")
suspend fun deleteCompleted(): Int
```

Be precise with delete conditions. A `DELETE` query without a `WHERE` clause removes every row in the table.

## Put the DAO behind a repository

```kotlin
class TaskRepository(private val dao: TaskDao) {
    val openTasks: Flow<List<TaskEntity>> = dao.observeOpenTasks()

    suspend fun add(title: String) {
        val cleanTitle = title.trim()
        if (cleanTitle.isNotEmpty()) dao.insert(TaskEntity(title = cleanTitle))
    }

    suspend fun complete(id: Int) {
        dao.setDone(taskId = id, done = true)
    }

    suspend fun remove(id: Int) {
        dao.deleteById(id)
    }
}
```

The repository gives the UI meaningful actions and keeps persistence details out of composables. Call its suspend functions from a ViewModel coroutine and collect its Flow from the UI lifecycle-awarely.

## Transactions for related changes

Use a transaction when a group of database operations must succeed or fail together. For example, moving a task between tables should not leave the task in neither table if an operation fails. Room provides `@Transaction` for DAO methods that coordinate multiple queries.

## Common mistakes

- Doing database work on the UI thread can freeze the screen. Use `suspend` and `Flow` appropriately.
- Using a title as the update key can modify multiple records. Prefer the primary key.
- Building SQL by concatenating user input is unsafe and error-prone. Use named query parameters.
- Ignoring affected-row counts can hide stale IDs or failed edits.
- A broad delete query can erase data. Review the predicate before running it.

## Questions with answers

1. **What do CRUD letters mean?** Create, Read, Update, and Delete.
2. **Why does a task need a primary key?** It uniquely identifies one stored row even when titles repeat.
3. **When should a query return `Flow<List<TaskEntity>>`?** When consumers should receive updated lists as the database changes.
4. **What does an update count of zero tell us?** No row matched the supplied ID or condition.
5. **Why use a repository?** It separates app rules and data access from the UI.

## Solved exercises

1. **Insert a note called `Plan weekend`.**

   ```kotlin
   taskDao.insert(TaskEntity(title = "Plan weekend"))
   ```

2. **Observe tasks in ascending ID order.**

   ```kotlin
   @Query("SELECT * FROM tasks ORDER BY id ASC")
   fun observeById(): Flow<List<TaskEntity>>
   ```

3. **Set task 8 to incomplete.**

   ```kotlin
   taskDao.setDone(taskId = 8, done = false)
   ```

4. **Delete only completed tasks and report how many were removed.**

   ```kotlin
   @Query("DELETE FROM tasks WHERE isDone = 1")
   suspend fun deleteCompleted(): Int
   ```

## Solved coding challenge: task actions

Create DAO methods to list open tasks, update a title, and delete by ID:

```kotlin
@Dao
interface TaskActionsDao {
    @Query("SELECT * FROM tasks WHERE isDone = 0 ORDER BY title")
    fun observeOpen(): Flow<List<TaskEntity>>

    @Query("UPDATE tasks SET title = :newTitle WHERE id = :taskId")
    suspend fun rename(taskId: Int, newTitle: String): Int

    @Query("DELETE FROM tasks WHERE id = :taskId")
    suspend fun remove(taskId: Int): Int
}
```

A caller should trim and validate `newTitle` before calling `rename`, then check whether the returned count is greater than zero.

## Chapter recap

Room DAOs declare inserts, queries, updates, and deletes. Use stable IDs, parameterized SQL, asynchronous calls, and narrow delete conditions. Repositories provide a clean boundary between the database and the rest of the app.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
