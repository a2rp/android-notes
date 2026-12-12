# Chapter 058 - Persist Structured Data with Room

## What is Room?

Room is a persistence library that provides an abstraction over a local SQLite database. It is useful for structured app data that needs queries, relationships, sorting, and durable storage.

A Room database typically includes:

- **Entity**: describes a table and its columns.
- **DAO**: declares insert, update, delete, and query operations.
- **Database**: connects entities and DAOs.

## Define an entity

```kotlin
@Entity(tableName = "lessons")
data class LessonEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val durationMinutes: Int,
    val isComplete: Boolean = false
)
```

The primary key uniquely identifies a record. Entity fields become stored columns. Validate values before inserting them if they must follow business rules.

## Define a DAO

```kotlin
@Dao
interface LessonDao {
    @Query("SELECT * FROM lessons ORDER BY title")
    fun observeAll(): Flow<List<LessonEntity>>

    @Insert
    suspend fun insert(lesson: LessonEntity): Long

    @Delete
    suspend fun delete(lesson: LessonEntity)
}
```

Room checks many queries during compilation. A Flow query emits updated results when the table changes. Suspend functions allow database operations without blocking the main thread.

## Create the database

```kotlin
@Database(entities = [LessonEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun lessonDao(): LessonDao
}
```

Create a database instance in a controlled application-level provider or dependency container. Avoid creating a new database on every screen composition.

## Use a repository

A repository can expose domain-friendly data and hide DAO details:

```kotlin
class RoomLessonRepository(private val dao: LessonDao) {
    fun observeLessons(): Flow<List<LessonEntity>> = dao.observeAll()

    suspend fun addLesson(title: String, minutes: Int) {
        require(title.isNotBlank())
        require(minutes > 0)
        dao.insert(LessonEntity(title = title.trim(), durationMinutes = minutes))
    }
}
```

In a larger app, map database entities to domain models instead of exposing database types everywhere.

## Schema changes and migrations

When an entity changes, the database schema version may need to change. A migration describes how to transform existing user data. Do not use destructive migration in production unless losing local data is explicitly acceptable. Test migrations with representative old schemas.

## Questions with solved answers

### 1. What is an entity?

A Kotlin data model annotated to represent a database table and its columns.

### 2. What is a DAO?

A Data Access Object that declares database queries and mutation operations.

### 3. Why use `suspend` for insert operations?

It allows the operation to run asynchronously without blocking the UI thread.

### 4. What does a Flow query provide?

It can emit the query result initially and again when relevant table data changes.

### 5. What is a migration?

A defined transformation that updates an existing database schema while preserving user data.

## Exercises with solutions

### Exercise 1: Choose a primary key

Two lessons can have the same title. Can title alone reliably identify one lesson?

**Solution:** No. Use a unique ID as the primary key so identical titles remain distinct.

### Exercise 2: Choose persistence

A task list must remain after app restarts and support filtering by completion. Which storage fits?

**Solution:** A Room database is a suitable choice for structured records and queries.

### Exercise 3: Avoid main-thread work

A DAO query takes a noticeable amount of time. Should the UI call it synchronously on the main thread?

**Solution:** No. Use suspend functions or Flow and collect results asynchronously through a repository and state holder.

### Exercise 4: Update an entity schema

You add a `createdAt` column to an existing app database. What must be planned?

**Solution:** Increment the schema version and provide a migration that creates and populates the new column as needed, then test it.

## Coding challenge: Build a task DAO

### Task

Define a Room entity for a task with ID, title, and completion status. Define DAO queries to observe incomplete tasks and mark a task complete.

### Solved answer

```kotlin
@Entity(tableName = "tasks")
data class TaskEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val isComplete: Boolean = false
)

@Dao
interface TaskDao {
    @Query("SELECT * FROM tasks WHERE isComplete = 0 ORDER BY title")
    fun observeOpenTasks(): Flow<List<TaskEntity>>

    @Query("UPDATE tasks SET isComplete = 1 WHERE id = :taskId")
    suspend fun markComplete(taskId: Long)
}
```

The query emits the open task list as it changes. The update targets one record by its ID. Validate that the affected record exists or provide suitable feedback in the repository if needed.

## Chapter recap

- Room is suited to durable structured local data.
- Entities define tables, DAOs define access, and the database connects them.
- Use Flow for observable query results and suspend functions for mutations.
- Keep database access behind a repository.
- Plan and test migrations to preserve existing user data.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
