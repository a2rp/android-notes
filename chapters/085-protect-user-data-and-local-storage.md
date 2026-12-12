# Chapter 085 - Protect User Data and Local Storage

Local data can include names, messages, tokens, location, and files. Decide what must be stored, who needs access, how long it should remain, and what should happen on sign-out or account deletion.

## Choose storage intentionally

- Room for structured records and relationships.
- Internal files for private app-owned documents.
- Preferences or DataStore for small settings.
- Cache for data that can be recreated.
- System document/media APIs for user-selected shared content.

Do not save the same sensitive value in multiple places without a clear reason. More copies create more cleanup and exposure risks.

## Minimize and protect sensitive data

Collect only what the feature needs. Use Android Keystore-backed cryptographic keys when encryption at rest is required. Keep key material out of source code and ordinary files. Use established platform or vetted library primitives rather than inventing encryption algorithms.

Encryption at rest is only one layer. Protect app entry points, authenticate users, authorize server access, secure backups, and avoid logging private data.

## Clear data appropriately

On sign-out, remove user-specific tokens and in-memory state. Decide whether offline content should be kept for the next sign-in or deleted. Provide a clear account-data deletion flow when the product supports it.

```kotlin
suspend fun signOut() {
    tokenStore.clear()
    userDatabase.clearUserData()
    sessionState.value = Session.SignedOut
}
```

If shared-device or multi-account use is supported, scope records to account IDs so one account cannot accidentally see another account's cached data.

## Backups and screenshots

Review backup behavior for sensitive files and database records. Protect or exclude data according to user expectations and product requirements. For highly sensitive screens, consider whether screenshots or recent-app previews should reveal information, while respecting platform behavior and accessibility needs.

## Questions with answers

1. **What should be stored in a cache?** Re-creatable data, never the only copy of important user content.
2. **Where should cryptographic keys live?** In platform-backed key storage rather than hard-coded source or plain files.
3. **What should sign-out clear?** Credentials and user-specific session state, plus cached personal data according to the app's policy.
4. **Does encryption remove the need for access control?** No. It complements access control and data minimization.
5. **Why review backups?** Sensitive app data may otherwise be copied beyond the intended device lifecycle.

## Solved exercises

1. **The app stores a user's token in a debug log.** Remove it and rotate the credential if exposed.
2. **A shopping app saves product thumbnails that can be downloaded again.** Cache is appropriate.
3. **A shared tablet supports multiple accounts.** Associate private records with an account and filter every query by that account.
4. **An app keeps a password after sign-out.** Remove it and use a safer authentication/session design.

## Solved coding challenge: account-scoped query

```kotlin
@Entity(
    tableName = "notes",
    indices = [Index(value = ["accountId", "noteId"], unique = true)]
)
data class NoteEntity(
    @PrimaryKey val noteId: Long,
    val accountId: String,
    val text: String
)

@Dao
interface NoteDao {
    @Query("SELECT * FROM notes WHERE accountId = :accountId ORDER BY noteId DESC")
    fun observeNotes(accountId: String): Flow<List<NoteEntity>>

    @Query("DELETE FROM notes WHERE accountId = :accountId")
    suspend fun deleteAccountNotes(accountId: String): Int
}
```

Filtering by account prevents accidental cross-account display when the DAO is always called with the active account. The server must still enforce authorization for remote records.

## Chapter recap

Minimize local sensitive data, choose storage by data shape and lifetime, protect keys with platform mechanisms, scope records to accounts, review backups, and clear session data deliberately.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
