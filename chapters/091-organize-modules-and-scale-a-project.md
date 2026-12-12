# Chapter 091 - Organize Modules and Scale a Project

A small Android app can begin as one module. As the team and features grow, modules can improve ownership, build isolation, reuse, and testing. More modules also add configuration and dependency complexity, so split when a clear boundary exists.

## Common module roles

- **App module:** application entry point, top-level navigation, and final packaging.
- **Feature module:** a user-facing capability such as tasks or profile.
- **Core module:** shared infrastructure such as networking, database, or design components.
- **Domain module:** business rules and use cases independent of UI frameworks, when that separation is valuable.

A typical dependency direction is app to features, features to domain and core APIs, and concrete data implementations toward core contracts. Avoid cycles: if module A needs B and B also needs A, redesign the boundary.

## Split by responsibility

Before making a module, ask:

- Does this feature have a clear API and owner?
- Can it be built or tested independently?
- Is the code genuinely reused or just used twice by one feature?
- Will the split reduce coupling or merely move files?

Do not create a module for every class. Start with cohesive packages, then split when a measurable organizational or build need appears.

## Define module APIs

Expose only the types that other modules need. Keep implementation details internal. Prefer interfaces or public entry points at the boundary instead of allowing unrelated modules to reach into implementation packages.

## Build and testing considerations

Each module adds Gradle configuration and can affect build time. Use convention plugins or shared build logic to keep configuration consistent when the project is sufficiently large. Test module boundaries and verify the app assembles from the root project.

## Questions with answers

1. **Why split a project into modules?** To improve boundaries, reuse, team ownership, testability, or build organization.
2. **Should every class become its own module?** No. Modules should represent cohesive responsibilities.
3. **What is a dependency cycle?** A chain where modules depend on each other in a loop, making boundaries unclear.
4. **Where should application packaging usually happen?** In the app module.
5. **What should be considered before extracting a shared core module?** Whether the abstraction is stable and truly shared, and whether it reduces coupling.

## Solved exercises

1. **Two feature modules import each other's implementation classes.** Move shared contracts to a lower-level API module or redesign so dependency flows one direction.
2. **A single class is used by two screens in one feature.** Keep it in the feature package unless a real independent module boundary is needed.
3. **A core module contains unrelated UI and database code.** Split by coherent responsibility or narrow its API.
4. **Build time increased after adding many tiny modules.** Reassess whether each split provides enough value and consolidate overly granular modules.

## Solved coding challenge: dependency graph

```text
:app -> :feature:tasks
:app -> :feature:profile
:feature:tasks -> :core:design
:feature:tasks -> :domain:tasks
:domain:tasks -> :core:task-api
:data:tasks -> :domain:tasks
:data:tasks -> :core:database
```

This graph avoids a dependency from domain back to UI. The app or dependency injection setup can connect the domain contract to the data implementation. No arrow should lead back to a module that already depends on the current one.

## Chapter recap

Use modules to enforce meaningful boundaries, not as a goal by themselves. Keep dependency flow one-way, expose small APIs, and balance modularity benefits against Gradle and maintenance costs.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
