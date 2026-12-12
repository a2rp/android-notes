# Chapter 095 - Review Android Concepts with Solved Questions

Use these questions to check how Android concepts fit together. Try answering before reading each solution, then explain the reasoning in your own words.

## Questions with solutions

1. **What is the difference between an Activity and a composable?** An Activity is an Android component and lifecycle owner that hosts app UI. A composable is a function that describes part of a Compose interface.
2. **Why should a ViewModel not store an Activity?** The Activity can be recreated, and a retained reference can leak the old instance. Store app state and use application-scoped dependencies where needed.
3. **What is recomposition?** Compose re-executes composable functions whose observed state or inputs changed, updating the UI description.
4. **When do you use `rememberSaveable`?** For small UI state that should survive configuration changes and supported state restoration, such as text entered in a field.
5. **When should state be hoisted?** When multiple composables need to observe or change the same state, move it to their lowest common owner.
6. **Why use a repository?** It gives the rest of the app a stable data boundary and coordinates local and remote sources.
7. **What is the role of a DAO?** It defines database operations and queries for Room.
8. **Why are database queries asynchronous?** They can take time and must not block the main thread.
9. **What is the purpose of a migration?** To transform an existing database schema while preserving user data across app updates.
10. **When is WorkManager appropriate?** For deferrable work that should persist beyond a screen or process lifetime.
11. **Does a service automatically create a background thread?** No. Service callbacks normally run on the main thread unless work is explicitly moved.
12. **What does a foreground service communicate to the user?** That an ongoing, noticeable task is active, accompanied by a notification.
13. **What is the difference between a permission and authorization?** Permission is platform-granted access to a capability. Authorization decides whether a user may perform a particular app or server operation.
14. **How should a network failure be represented?** As explicit UI state, distinguishing connection, HTTP, parsing, and cancellation cases where useful.
15. **Why use DTO-to-domain mapping?** It isolates app models from external API representations.
16. **Why must incoming deep links be validated?** They are external input and may be malformed or point to unavailable or restricted records.
17. **What makes a Compose test resilient?** It interacts with semantics and verifies user-visible behavior instead of fixed coordinates or implementation details.
18. **What should be reviewed before release?** Configuration, permissions, security, accessibility, version, migrations, signing, and install/upgrade flows.
19. **What should be measured before performance tuning?** The real startup or interaction bottleneck under representative conditions.
20. **Why are hard-coded client secrets unsafe?** A packaged app can be inspected, so privileged secrets can be extracted.

## Solved reasoning exercise

**Scenario:** A screen is blank for several seconds, then crashes when offline. How would you investigate?

**Solution:** Reproduce offline and inspect the exception stack trace, beginning at the first app-owned frame. Check whether the screen blocks on a network call or assumes a non-null response. Move the request off the main thread, expose loading and error states, and use cached data or a retry action if appropriate. Add a deterministic test for the offline case and a UI test for the error state.

## Solved coding challenge: choose storage

For each value, choose storage and explain why:

- A list of tasks with completion state: **Room**, because records need queries and durable structured storage.
- A theme preference: **DataStore**, because it is a small app setting.
- A temporary image thumbnail: **cache**, because it can be recreated.
- A document selected by the user: **content URI**, because the system picker grants scoped access.
- A privileged server password: **nowhere in the app**; keep it on a trusted server.

## Chapter recap

Android development combines component lifecycles, UI state, local and remote data, background work, security, testing, and release practices. The key skill is choosing the right owner and boundary for each responsibility.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
