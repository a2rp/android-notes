# Chapter 108 - Work with Android Fragments and Their Lifecycle

A Fragment is a reusable portion of an Android UI hosted by an Activity or another Fragment. Many modern apps use a single Activity with Compose navigation, but Fragment knowledge remains useful for existing View-based projects and interop.

## Host a Fragment

A View-based Activity can host fragments in a `FragmentContainerView`. A transaction adds or replaces a Fragment in that container.

```kotlin
supportFragmentManager.commit {
    replace<DetailsFragment>(R.id.fragment_container)
    setReorderingAllowed(true)
}
```

Use the FragmentManager and navigation approach established by the app. Avoid manually creating multiple overlapping copies when restoring after process recreation.

## Fragment lifecycle versus view lifecycle

A Fragment instance can outlive its view. The view has its own lifecycle and can be destroyed while the Fragment remains on the back stack. Observe UI data with `viewLifecycleOwner`, not the Fragment instance, when updating a view.

```kotlin
viewModel.state.observe(viewLifecycleOwner) { state ->
    render(state)
}
```

With coroutines, collect flows using `viewLifecycleOwner.lifecycleScope` and repeat collection only while the view is active.

## Clean up view references

When using View Binding in a Fragment, clear the binding when the view is destroyed so the Fragment does not retain the old view hierarchy.

```kotlin
private var _binding: FragmentDetailsBinding? = null
private val binding get() = requireNotNull(_binding)

override fun onCreateView(
    inflater: LayoutInflater,
    container: ViewGroup?,
    savedInstanceState: Bundle?
): View {
    _binding = FragmentDetailsBinding.inflate(inflater, container, false)
    return binding.root
}

override fun onDestroyView() {
    _binding = null
    super.onDestroyView()
}
```

Do not keep an Activity or view reference in a long-lived singleton.

## Share data between destinations

Share screen state through a ViewModel with the right scope or pass small navigation arguments. Avoid using a global mutable object for screen communication. Persist important data in a repository rather than relying on a Fragment instance surviving process death.

## Questions with answers

1. **Can a Fragment instance outlive its view?** Yes. The view lifecycle is separate.
2. **Which lifecycle owner should observe UI data?** `viewLifecycleOwner` for view-bound rendering.
3. **Why clear a Fragment binding in `onDestroyView()`?** To release the destroyed view hierarchy and prevent leaks.
4. **Should large durable objects be passed as navigation arguments?** No. Pass identifiers or small values and load durable data through a repository.
5. **What is a Fragment useful for today?** Reusable View-based screens and compatibility with existing Fragment architecture.

## Solved exercises

1. **A Fragment updates a destroyed view after returning from the back stack.** Tie observation to the view lifecycle and remove old view references.
2. **A binding field leaks the previous screen.** Set the nullable binding to null in `onDestroyView()`.
3. **Two fragments need a selected lesson ID.** Share it through a scoped ViewModel or navigation result mechanism.
4. **A Fragment recreates data after rotation by using a mutable field.** Move durable state to a ViewModel/repository and restore transient input appropriately.

## Solved coding challenge: lifecycle-aware Flow collection

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { state ->
            render(state)
        }
    }
}
```

Collection stops when the view is not started and resumes when it becomes active. The `render` function should update only the current view and should not retain it after `onDestroyView()`.

## Chapter recap

Fragments have both a component lifecycle and a separate view lifecycle. Use the view lifecycle for UI observation, clear view references, pass small arguments, and persist important data outside the Fragment instance.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
