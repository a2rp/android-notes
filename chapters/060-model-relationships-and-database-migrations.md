# Chapter 060 - Model Relationships and Database Migrations

A relational database stores related information in separate tables and connects rows through keys. Room relationships help represent those connections. A migration explains how to change a saved database schema while preserving existing user data.

## One-to-one relationship

A one-to-one relationship means one row corresponds to at most one row in another table. For example, a user may have one profile. A common design stores `userId` in the profile table and makes it unique.

```kotlin
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey val id: Int,
    val name: String
)

@Entity(
    tableName = "profiles",
    indices = [Index(value = ["userId"], unique = true)]
)
data class ProfileEntity(
    @PrimaryKey val id: Int,
    val userId: Int,
    val bio: String
)
```

A foreign key can enforce that every profile points to an existing user. Use a unique index when a user must not have multiple profiles.

## One-to-many relationship

One author can write many articles. Store the author's ID in each article row, rather than repeating author details in every article.

```kotlin
@Entity(tableName = "authors")
data class AuthorEntity(
    @PrimaryKey val authorId: Int,
    val name: String
)

@Entity(
    tableName = "articles",
    foreignKeys = [ForeignKey(
        entity = AuthorEntity::class,
        parentColumns = ["authorId"],
        childColumns = ["authorOwnerId"],
        onDelete = ForeignKey.CASCADE
    )],
    indices = [Index("authorOwnerId")]
)
data class ArticleEntity(
    @PrimaryKey val articleId: Int,
    val authorOwnerId: Int,
    val title: String
)
```

`CASCADE` means deleting an author also deletes related articles. Pick deletion behavior deliberately. If articles must remain, use a different policy and handle the relation explicitly.

## Read related records

A simple relation container can combine an author and their articles:

```kotlin
data class AuthorWithArticles(
    @Embedded val author: AuthorEntity,
    @Relation(
        parentColumn = "authorId",
        entityColumn = "authorOwnerId"
    )
    val articles: List<ArticleEntity>
)

@Dao
interface AuthorDao {
    @Transaction
    @Query("SELECT * FROM authors WHERE authorId = :id")
    suspend fun getAuthorWithArticles(id: Int): AuthorWithArticles?
}
```

`@Transaction` keeps the parent and child read consistent while Room gathers both parts.

## Many-to-many relationship

A learner can enroll in many courses, and each course can have many learners. Create a junction table with one row per enrollment:

```kotlin
@Entity(primaryKeys = ["learnerId", "courseId"])
data class EnrollmentEntity(
    val learnerId: Int,
    val courseId: Int
)
```

The composite primary key prevents the same learner-course pair from being inserted twice. The junction row can also hold enrollment date or progress when those details belong to the relationship.

## Why schema migrations matter

Suppose version 1 has a `tasks` table with `id` and `title`. Version 2 adds `isDone`. Existing users already have a version 1 database. A migration must add the new column and give old rows a sensible value.

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL(
            "ALTER TABLE tasks ADD COLUMN isDone INTEGER NOT NULL DEFAULT 0"
        )
    }
}
```

Then raise the database version to 2 and register the migration when building the database. For Boolean values, SQLite commonly stores `0` for false and `1` for true.

## Migration habits

- Increase the database version whenever the schema changes.
- Write a migration for each supported upgrade path, such as 1 to 2 and 2 to 3.
- Preserve meaningful existing data. Choose defaults carefully.
- Test migrations using a database created with the old schema.
- Avoid destructive fallback in apps with data users expect to keep.
- Keep entity definitions, migration SQL, and expected schema aligned.

## Questions with answers

1. **Where should a one-to-many foreign key usually live?** In the many-side table, such as `articles.authorOwnerId`.
2. **What does a junction table represent?** Each row represents one link between records in a many-to-many relationship.
3. **Why use `@Transaction` for a relation query?** It reads related rows consistently as one database operation.
4. **What must happen when an installed app opens a changed schema?** A registered migration must transform the old schema safely to the new version.
5. **What is a risk of destructive fallback?** It can erase the user's saved database during an upgrade.

## Solved exercises

1. **Connect each book to one library.** Add `libraryId` as a foreign key column on the books table, because many books can belong to one library.
2. **Prevent duplicate club memberships.** Use a membership junction table with composite primary key `(memberId, clubId)`.
3. **Add a non-null `priority` integer with default 0 to an existing tasks table.**

   ```sql
   ALTER TABLE tasks ADD COLUMN priority INTEGER NOT NULL DEFAULT 0;
   ```

4. **A migration changed version 3 to 4. Which database version should be declared?** Version 4, with the 3-to-4 migration registered.

## Solved coding challenge: learner courses

Model learners, courses, and enrollments so duplicate enrollment is impossible:

```kotlin
@Entity
data class LearnerEntity(@PrimaryKey val learnerId: Int, val name: String)

@Entity
data class CourseEntity(@PrimaryKey val courseId: Int, val title: String)

@Entity(primaryKeys = ["learnerId", "courseId"])
data class EnrollmentEntity(val learnerId: Int, val courseId: Int)
```

Add foreign keys from `EnrollmentEntity.learnerId` to `LearnerEntity.learnerId` and from `courseId` to `CourseEntity.courseId` in a production schema. The pair of primary-key columns already ensures each learner can enroll in a given course only once.

## Chapter recap

Use foreign keys and junction tables to model relationships without duplicating data. Version schema changes and provide tested migrations so returning users keep their records when the app is updated.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
