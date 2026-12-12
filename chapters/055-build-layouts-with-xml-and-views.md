# Chapter 055 - Build Layouts with XML and Views

## What is the View system?

The View system builds interfaces from View objects arranged in ViewGroup containers. Layout XML can describe that hierarchy, while Kotlin code connects behavior and state. You will encounter this approach in many existing Android projects.

Common Views include TextView, Button, EditText, ImageView, and RecyclerView. Common containers include ConstraintLayout, LinearLayout, and FrameLayout.

## A simple layout file

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Study plan" />

    <Button
        android:id="@+id/startButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Start" />
</LinearLayout>
```

`match_parent` requests the available parent size. `wrap_content` requests enough space for content. Layout dimensions use density-independent units such as dp rather than raw pixels.

## Connect a layout with ViewBinding

ViewBinding generates references based on XML view IDs. An Activity can inflate a binding and set it as content:

```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        binding.startButton.setOnClickListener {
            binding.titleText.text = "Let's begin"
        }
    }
}
```

This assumes ViewBinding is enabled and the layout file is named `activity_main.xml`. Binding property names are generated from view IDs.

## Layout containers

- **LinearLayout** places children in a row or column.
- **ConstraintLayout** positions elements using constraints and can build complex layouts with fewer nested containers.
- **FrameLayout** stacks children in a frame and can host overlays or a fragment container.

Choose a layout that is simple and adaptable. Deep nesting can make measurement and maintenance harder.

## Handle clicks and state

A click listener reports a user action. Keep the displayed UI synchronized with the real state rather than treating a changed label as permanent data. A saved task still needs persistence in a repository or database.

Avoid storing a View reference beyond the view's lifecycle. In a Fragment, clear binding references when the view is destroyed.

## Resources and accessibility

Put user-facing text in string resources rather than hard-coding it in XML. Use meaningful labels and content descriptions. Ensure controls have appropriate touch targets and that text can grow with user font settings.

## Questions with solved answers

### 1. What is a ViewGroup?

A container that can hold and arrange child Views.

### 2. What does `wrap_content` mean?

The view requests enough space to fit its content, within its parent constraints.

### 3. Why use ViewBinding?

It provides generated type-safe references to XML views instead of repeated manual lookup calls.

### 4. Which unit is appropriate for layout dimensions?

Use dp for layout sizes and spacing. Text size should use sp.

### 5. Why clear Fragment binding references?

The Fragment can outlive its View. Keeping the old binding can retain destroyed Views and leak memory.

## Exercises with solutions

### Exercise 1: Choose dimensions

A title should use the parent width and only as much height as needed. Which layout values fit?

**Solution:** `layout_width="match_parent"` and `layout_height="wrap_content"`.

### Exercise 2: Connect a button

How can an Activity respond to `startButton` clicks with ViewBinding?

**Solution:** Set a listener using `binding.startButton.setOnClickListener { ... }`.

### Exercise 3: Fix hard-coded text

The XML contains `android:text="Save"`. What is a better production approach?

**Solution:** Reference a string resource such as `@string/save_button` and define it in the resource values file.

### Exercise 4: Spot the leak

A Fragment keeps its old binding after `onDestroyView`. What should it do?

**Solution:** Clear the binding reference when the view is destroyed so the old view hierarchy can be released.

## Coding challenge: Build a small XML task row

### Task

Create an XML row with a task title and a completion button, then describe how ViewBinding would handle the click.

### Solved answer

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:gravity="center_vertical"
    android:orientation="horizontal"
    android:padding="12dp">

    <TextView
        android:id="@+id/taskTitle"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Review ViewBinding" />

    <Button
        android:id="@+id/completeButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Complete" />
</LinearLayout>
```

With a generated binding, set `binding.completeButton.setOnClickListener { onComplete(taskId) }`. Pass the task ID to a state owner, update the data source, and then render the new state. Do not treat only a changed button label as persisted completion.

## Chapter recap

- XML describes View hierarchies and layout parameters.
- ViewGroups arrange child Views.
- ViewBinding provides typed references for layout IDs.
- Use resources for text and dp/sp for dimensions.
- Respect view lifecycle and accessibility when maintaining View-based screens.

## References

- [Android Developers documentation](https://developer.android.com/guide); [Views and layouts](https://developer.android.com/develop/ui/views/layout/declaring-layout)
