# Chapter 094 - Build a Complete Study Tracker Project

This project combines Compose, ViewModel state, Room, repositories, validation, and tests. The goal is a small task tracker where a learner can add study tasks, mark them complete, and delete them.

## Define the data model

```kotlin
@Entity(tableName = "study_tasks")
data class StudyTaskEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val isComplete: Boolean = false,
    val createdAtMillis: Long = System.currentTimeMillis()
)
```

The database stores records durably. A primary key lets the app update a single task even when titles repeat.

## Create the DAO and database

```kotlin
@Dao
interface StudyTaskDao {
    @Query("SELECT * FROM study_tasks ORDER BY createdAtMillis DESC")
    fun observeAll(): Flow<List<StudyTaskEntity>>

    @Insert
    suspend fun insert(task: StudyTaskEntity): Long

    @Query("UPDATE study_tasks SET isComplete = :complete WHERE id = :id")
    suspend fun setComplete(id: Long, complete: Boolean): Int

    @Query("DELETE FROM study_tasks WHERE id = :id")
    suspend fun delete(id: Long): Int
}
```

```kotlin
@Database(entities = [StudyTaskEntity::class], version = 1)
abstract class StudyDatabase : RoomDatabase() {
    abstract fun studyTaskDao(): StudyTaskDao
}
```

A real app should create the database once through a dependency container and add migrations when the schema changes.

## Add a repository

```kotlin
class StudyTaskRepository(private val dao: StudyTaskDao) {
    val tasks = dao.observeAll()

    suspend fun add(title: String): Result<Unit> {
        val cleaned = title.trim()
        if (cleaned.isBlank()) return Result.failure(IllegalArgumentException("Enter a task"))
        dao.insert(StudyTaskEntity(title = cleaned))
        return Result.success(Unit)
    }

    suspend fun setComplete(id: Long, complete: Boolean) = dao.setComplete(id, complete)
    suspend fun delete(id: Long) = dao.delete(id)
}
```

The repository validates user input and offers task-focused actions. Room calls remain asynchronous.

## Model screen state in a ViewModel

```kotlin
data class StudyUiState(
    val tasks: List<StudyTaskEntity> = emptyList(),
    val message: String? = null
)

class StudyViewModel(private val repository: StudyTaskRepository) : ViewModel() {
    val tasks = repository.tasks
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    private val _message = MutableStateFlow<String?>(null)
    val message = _message.asStateFlow()

    fun add(title: String) = viewModelScope.launch {
        repository.add(title)
            .onFailure { _message.value = it.message }
            .onSuccess { _message.value = null }
    }

    fun complete(task: StudyTaskEntity, checked: Boolean) = viewModelScope.launch {
        repository.setComplete(task.id, checked)
    }

    fun delete(task: StudyTaskEntity) = viewModelScope.launch {
        repository.delete(task.id)
    }
}
```

The ViewModel survives configuration changes and exposes observable state. A factory or dependency injection system supplies the repository.

## Compose the screen

```kotlin
@Composable
fun StudyScreen(viewModel: StudyViewModel) {
    val tasks by viewModel.tasks.collectAsStateWithLifecycle()
    var title by rememberSaveable { mutableStateOf("") }

    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Text("Study Tracker", style = MaterialTheme.typography.headlineMedium)
        Row(verticalAlignment = Alignment.CenterVertically) {
            OutlinedTextField(
                value = title,
                onValueChange = { title = it },
                label = { Text("New study task") },
                modifier = Modifier.weight(1f)
            )
            Button(onClick = {
                viewModel.add(title)
                title = ""
            }) { Text("Add") }
        }
        if (tasks.isEmpty()) Text("No study tasks yet")
        LazyColumn {
            items(tasks, key = { it.id }) { task ->
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Checkbox(
                        checked = task.isComplete,
                        onCheckedChange = { viewModel.complete(task, it) }
                    )
                    Text(task.title, Modifier.weight(1f))
                    TextButton(onClick = { viewModel.delete(task) }) { Text("Delete") }
                }
            }
        }
    }
}
```

The sample shows the main flow. A polished screen should preserve the typed title after validation failure, show errors accessibly, support confirmation for destructive actions when appropriate, and handle loading or database errors.

## Test the behavior

Test repository validation without a device, test the DAO with an in-memory Room database, and test the Compose flow through semantics. Important cases include blank title, duplicate titles, completion toggle, deletion, empty list, and data remaining after app restart.

## Solved project questions

1. **Where is the task persisted?** In a Room table through the DAO.
2. **Why use a Flow query?** The list updates automatically when task records change.
3. **Where is blank-title validation performed?** In the repository, with the UI also able to provide immediate feedback.
4. **Why key list items by ID?** Stable keys help Compose track the correct item when the list changes.
5. **What must be added before changing the schema?** A database version increment and tested migration.

## Solved project exercises

1. **Add a completed-task count.** Compute `tasks.count { it.isComplete }` from the current list and expose it as UI state or derive it in the screen.
2. **Sort incomplete tasks first.** Use a DAO order such as `ORDER BY isComplete ASC, createdAtMillis DESC`.
3. **Keep text after invalid submission.** Clear the text only after the repository reports success; display the validation message on failure.
4. **Add a due date.** Add a nullable due-date column, increment schema version, write a migration, and update entity, UI, and tests.

## Solved coding challenge: progress summary

```kotlin
data class ProgressSummary(val total: Int, val completed: Int) {
    val remaining: Int get() = total - completed
    val completionPercent: Int
        get() = if (total == 0) 0 else completed * 100 / total
}

fun summarize(tasks: List<StudyTaskEntity>) = ProgressSummary(
    total = tasks.size,
    completed = tasks.count { it.isComplete }
)
```

For 5 tasks with 2 complete, the result is total 5, completed 2, remaining 3, and 40 percent. For an empty list, percent is 0 and no division by zero occurs.

## Chapter recap

The study tracker combines durable Room storage, a repository boundary, ViewModel state, and a Compose screen. Build and test each layer, handle empty and invalid states, and migrate data safely as the project grows.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
