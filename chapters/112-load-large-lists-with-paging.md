# Chapter 112 - Load Large Lists with Paging

Loading thousands of records into memory at once can slow an app and waste network and battery resources. Paging loads data in manageable chunks as the user scrolls.

## Core Paging pieces

- **PagingSource:** loads a page from a source such as Room or a remote API.
- **Pager:** creates a stream of `PagingData` using a paging configuration.
- **PagingDataAdapter or Compose integration:** presents loaded items and requests more when needed.
- **RemoteMediator:** coordinates a network source with a local database for an offline-first list.

## Create a Pager from Room

```kotlin
@Dao
interface ArticleDao {
    @Query("SELECT * FROM articles ORDER BY publishedAt DESC")
    fun pagingSource(): PagingSource<Int, ArticleEntity>
}

class ArticleRepository(private val dao: ArticleDao) {
    fun articles(): Flow<PagingData<Article>> = Pager(
        config = PagingConfig(pageSize = 30, enablePlaceholders = false),
        pagingSourceFactory = { dao.pagingSource() }
    ).flow.map { page -> page.map { it.toDomain() } }
}
```

The DAO returns pages as needed. The page size is a starting point to measure and tune, not a universal value.

## Display pages in Compose

```kotlin
@Composable
fun ArticleList(viewModel: ArticleViewModel) {
    val items = viewModel.articles.collectAsLazyPagingItems()

    LazyColumn {
        items(items.itemCount) { index ->
            val article = items[index]
            if (article != null) ArticleRow(article)
        }
        if (items.loadState.append is LoadState.Loading) {
            item { CircularProgressIndicator() }
        }
    }
}
```

Handle initial loading, append loading, retry, and error states. A retry action can call `items.retry()`. Provide a useful empty state when loading completes with no records.

## RemoteMediator and local source of truth

For offline-first paging, Room can be the UI source of truth and a `RemoteMediator` fetches additional pages into the database. The UI observes the database PagingSource, so it can show cached rows while network work updates storage. Keep remote keys or equivalent pagination state transactionally consistent with inserted records.

## Questions with answers

1. **Why use Paging?** It loads large collections incrementally instead of keeping all records in memory.
2. **What creates new pages from a source?** A `Pager` configured with a `PagingSource` factory.
3. **What should the UI do when append loading fails?** Show an inline error and a retry action.
4. **What role does `RemoteMediator` serve?** It coordinates remote paging with a local database, often for offline-first behavior.
5. **Should page size be guessed permanently?** No. Measure performance and tune for the API and UI.

## Solved exercises

1. **A screen loads 20,000 rows into a list.** Replace the one-shot query with Paging and a paged database source.
2. **The first page is cached but the next network page fails.** Keep cached items visible and show an append error with retry.
3. **An empty query has no data.** Show an empty state after refresh loading succeeds with zero items.
4. **The same page appears twice after refresh.** Use stable item keys and ensure network page insertion/upsert and remote keys are correct.

## Solved coding challenge: expose paged lessons from a ViewModel

```kotlin
class LessonViewModel(repository: LessonRepository) : ViewModel() {
    val lessons: Flow<PagingData<Lesson>> = repository.lessons()
        .cachedIn(viewModelScope)
}
```

`cachedIn` shares paging work across collectors in the ViewModel scope, which helps configuration changes keep the current paging stream. The UI still handles loading, empty, and error states.

## Chapter recap

Paging handles large datasets in chunks. Use a PagingSource and Pager, display load states with retry, and add a RemoteMediator when remote pages must populate a local source of truth.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
