# Chapter 117 - Build Android App Widgets

An app widget displays a small amount of app content on the launcher or another supported host. It should answer a quick question or provide a focused action without requiring the full app to be open.

## Widget design principles

- Show a glanceable summary, not a compressed copy of the whole app.
- Use a clear action to open the relevant destination.
- Keep data fresh enough for the use case without frequent battery-heavy updates.
- Handle a signed-out state and missing data.
- Respect launcher resizing and different widget sizes.

## Choose a widget UI approach

Traditional widgets use `RemoteViews`, which supports a limited set of layouts and controls because the launcher renders the content. Glance offers a Kotlin and Compose-like way to describe widgets but still follows widget host update constraints. Choose based on the project and supported APIs.

Widgets are not ordinary in-process composables. They cannot freely run UI code continuously or update instantly for every data change.

## Update from persisted app state

A widget should read a small summary from an appropriate data source and render a snapshot. Schedule updates with the widget framework or trigger them after meaningful changes. Avoid polling at very short intervals.

```kotlin
class StudyWidgetReceiver : AppWidgetProvider() {
    override fun onUpdate(
        context: Context,
        manager: AppWidgetManager,
        ids: IntArray
    ) {
        ids.forEach { widgetId ->
            val views = RemoteViews(context.packageName, R.layout.study_widget)
            views.setTextViewText(R.id.widget_title, "Study tasks")
            views.setTextViewText(R.id.widget_summary, "3 tasks remaining")
            manager.updateAppWidget(widgetId, views)
        }
    }
}
```

This simplified example uses placeholder content. A real widget should load persisted state asynchronously and update each widget instance with the actual summary.

## Handle widget actions safely

Use explicit pending intents to open a screen or perform a supported action. Validate extras and treat them as untrusted. Keep widget actions small and provide visible confirmation in the app for destructive operations.

## Questions with answers

1. **What is a widget best for?** A brief glance at important information or a focused shortcut.
2. **Can a widget run continuous Compose UI updates?** No. Widget hosts apply update and rendering constraints.
3. **Why should a widget read persisted state?** It may render when the app process is not active.
4. **Why avoid very frequent refreshes?** They can waste battery and system resources.
5. **How should a widget handle sign-out?** Show a safe signed-out prompt or neutral state without exposing old account data.

## Solved exercises

1. **A widget refreshes every few seconds to show a task count.** Replace polling with meaningful update triggers or an appropriate system update interval.
2. **A widget shows the previous account's private summary after sign-out.** Clear account-scoped data and refresh widgets to a signed-out state.
3. **A widget's remove action immediately deletes data with no recovery.** Use a safer confirmation flow or provide undo in the app.
4. **A widget is unreadable when resized smaller.** Define compact and expanded layouts and test multiple widget sizes.

## Solved coding challenge: open the task list

```kotlin
fun taskListPendingIntent(context: Context): PendingIntent {
    val intent = Intent(context, MainActivity::class.java)
        .putExtra("destination", "tasks")
    return PendingIntent.getActivity(
        context,
        200,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
}
```

Attach this explicit pending intent to the widget's open action. The Activity should validate the destination value and route through the app's normal navigation logic.

## Chapter recap

Widgets provide glanceable, periodically refreshed content outside the app. Design for multiple sizes, read persisted state, update efficiently, and validate widget actions.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
