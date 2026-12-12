# Chapter 111 - Use Room Transactions, Indexes, and Database Tests

Room already covers basic entities and DAO operations. This chapter focuses on keeping related changes consistent, making common queries efficient, and verifying real SQL behavior.

## Use a transaction for a group of changes

A transaction applies several database operations as one unit. If one operation fails, the database can roll back the whole group.

```kotlin
@Dao
abstract class StudyDao {
    @Insert
    abstract suspend fun insertTask(task: StudyTaskEntity): Long

    @Insert
    abstract suspend fun insertLog(log: StudyLogEntity)

    @Transaction
    open suspend fun addTaskWithLog(task: StudyTaskEntity, log: StudyLogEntity): Long {
        val id = insertTask(task)
        insertLog(log.copy(taskId = id))
        return id
    }
}
```

The exact DAO shape depends on Room version and generated code rules. A transaction is important when partial success would leave inconsistent data.

## Add indexes for queried columns

An index can speed up lookups and sorting but consumes space and adds work to inserts and updates. Index columns used frequently in filters, joins, or order conditions after measuring query behavior.

```kotlin
@Entity(
    tableName = "study_tasks",
    indices = [Index(value = ["isComplete", "createdAtMillis"])]
)
data class StudyTaskEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val isComplete: Boolean,
    val createdAtMillis: Long
)
```

Composite index order matters. An index beginning with `isComplete` may help queries filtering by `isComplete`; it may not serve every query that filters only on a later column.

## Test queries with an in-memory database

```kotlin
@get:Rule
val instantTaskExecutorRule = InstantTaskExecutorRule()

private lateinit var database: StudyDatabase
private lateinit var dao: StudyDao

@Before
fun createDb() {
    database = Room.inMemoryDatabaseBuilder(
        ApplicationProvider.getApplicationContext(),
        StudyDatabase::class.java
    ).allowMainThreadQueries().build()
    dao = database.studyDao()
}

@After
fun closeDb() {
    database.close()
}
```

Allowing main-thread queries is acceptable for a small isolated test database, not for production. Test inserts, query filters, ordering, relations, constraints, and migrations.

## Test transactions and constraints

Create data that should succeed, verify the result, then create a case that should fail, such as a duplicate unique value. Confirm that transaction behavior leaves the database in a consistent state.

## Questions with answers

1. **What does a transaction provide?** Atomic behavior for a group of database operations.
2. **Should every column be indexed?** No. Indexes have storage and write costs; index measured query paths.
3. **Why test a DAO with an in-memory Room database?** It exercises actual SQL and Room mapping rather than only a mocked method.
4. **Is `allowMainThreadQueries()` appropriate in the app?** Usually no. It is a testing convenience for a small in-memory database.
5. **Why does composite index order matter?** The database can efficiently use index prefixes, so column order should match common query patterns.

## Solved exercises

1. **Insert an order and its line items, and neither should be saved alone.** Perform them in one transaction.
2. **A frequently filtered task column is slow.** Inspect the query plan and consider an index on the filtered column.
3. **A DAO is mocked in every test, so a SQL typo is not caught.** Add an in-memory database test for the query.
4. **An index speeds reads but inserts slow down.** Measure workload tradeoffs and remove indexes that do not justify their cost.

## Solved coding challenge: transaction-safe transfer

```kotlin
@Dao
abstract class WalletDao {
    @Query("UPDATE wallets SET balance = balance - :amount WHERE id = :fromId AND balance >= :amount")
    abstract suspend fun debit(fromId: Long, amount: Long): Int

    @Query("UPDATE wallets SET balance = balance + :amount WHERE id = :toId")
    abstract suspend fun credit(toId: Long, amount: Long): Int

    @Transaction
    open suspend fun transfer(fromId: Long, toId: Long, amount: Long): Boolean {
        require(amount > 0)
        if (debit(fromId, amount) != 1) return false
        if (credit(toId, amount) != 1) error("Destination wallet was not found")
        return true
    }
}
```

The transaction prevents a successful debit from being committed without its credit. A real financial system needs stronger domain, precision, audit, concurrency, and server-side protections than this teaching example.

## Chapter recap

Use transactions when related writes must stay consistent, add indexes only for measured query needs, and test Room queries against an in-memory database. Validate both successful operations and failure rollback behavior.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
