# Chapter 092 - Use Libraries and Manage Dependency Updates

Libraries add tested capabilities such as navigation, database access, serialization, and testing. Every dependency also adds code, maintenance needs, and possible security risk. Add only what the app needs and review it over time.

## Declare dependencies centrally

A Gradle version catalog can keep dependency coordinates and versions in one place:

```toml
[versions]
room = "2.x.x"

[libraries]
androidx-room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
```

The version above is a placeholder, not a recommended current release. In a real project, choose a compatible maintained version and follow the project's dependency policy.

## Avoid unnecessary duplication

If many modules use the same library, centralize its version. Do not add multiple libraries that solve the same problem unless there is a clear reason. Remove unused dependencies to reduce build time and attack surface.

## Update safely

1. Review the release notes and compatibility requirements.
2. Update one related group at a time.
3. Resolve API changes and deprecations.
4. Run unit tests, instrumentation tests, and release build checks.
5. Review dependency and license changes.
6. Commit the update separately for easy review or rollback.

Automated version suggestions are helpful, but updates should be reviewed and tested. A successful build alone does not prove behavior is correct.

## Protect dependency supply chain

Use trusted repositories and pinned versions or constraints as appropriate. Review unexpected transitive dependencies. Avoid copying arbitrary binary artifacts into the project. Keep dependency credentials in protected configuration and verify reproducible build practices when the project requires them.

## Questions with answers

1. **Why use a version catalog?** It centralizes versions and makes dependency declarations consistent.
2. **Should every suggested library update be merged automatically?** No. Review compatibility and test behavior.
3. **Why remove unused dependencies?** They add maintenance and security surface without providing value.
4. **What is a transitive dependency?** A library pulled in by another dependency.
5. **What should be tested after a major library update?** Relevant unit, integration, UI, and release build behavior.

## Solved exercises

1. **Three modules use different versions of the same UI library.** Centralize and align compatible versions.
2. **A dependency has not been used in a year.** Confirm it is unused, remove it, and run build/tests.
3. **A dependency update compiles but navigation breaks.** Add or update behavior tests and verify the affected flows before release.
4. **A private artifact repository password appears in a Gradle file.** Move it to protected local or CI configuration and rotate it if committed.

## Solved coding challenge: dependency review checklist

```text
For each dependency answer:
- What feature requires it?
- Is it maintained and compatible with our toolchain?
- What transitive libraries does it add?
- Does its license fit the project?
- Are tests and release builds passing after the update?
```

If a dependency has no clear purpose or cannot pass review, do not add or update it until the issue is resolved.

## Chapter recap

Centralize dependency versions, add only necessary libraries, inspect transitive changes, and update incrementally. Build success is one check among behavior tests, compatibility, license, and security review.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
