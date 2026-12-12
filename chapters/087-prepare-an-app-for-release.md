# Chapter 087 - Prepare an App for Release

A release build is the version intended for distribution. Before shipping, verify the app's behavior, privacy, accessibility, performance, and configuration on realistic devices.

## Release readiness checklist

- Confirm the release application ID and version name/code.
- Remove debug-only screens, logs, test data, and endpoints.
- Verify permissions are necessary and explained.
- Test fresh install, upgrade, sign-in, sign-out, offline, and error flows.
- Check accessibility, screen sizes, and larger text.
- Confirm analytics and crash reporting avoid sensitive data.
- Review third-party licenses and dependency versions.
- Verify backup and data deletion behavior.
- Create and test a signed release artifact.

## Build variants

Use separate debug and release configuration for endpoints, logging, and feature flags. Do not rely on a developer's local environment for release values. Review the merged manifest and final artifact because build configuration can combine settings from several sources.

## Versioning

Increase the version code for each accepted release so update systems can distinguish newer builds. The version name is the human-readable label, such as `1.4.0`. Follow a consistent versioning strategy and document breaking changes.

## Test upgrade paths

Users do not always install from a clean state. Test upgrades from supported prior versions, especially after database changes. Verify that existing accounts, saved data, and settings remain correct.

## Questions with answers

1. **Should release builds point to a local development server?** No. Verify the production service configuration.
2. **What is the version code for?** A monotonically increasing integer used to identify build ordering.
3. **Why test an upgrade instead of only a fresh install?** Existing users have persisted data and old schemas that must continue to work.
4. **Should debug logs remain in a release?** Remove or restrict diagnostic output and redact anything sensitive.
5. **What should be reviewed in the final manifest?** Components, exported status, permissions, intent filters, and service declarations.

## Solved exercises

1. **A release build shows sample user data.** Remove test fixtures from release configuration and verify a clean install.
2. **Version code stayed the same as the prior upload.** Increment it before creating the next release artifact.
3. **A database migration only tested on a fresh install.** Create a prior-version database and test the migration upgrade path.
4. **A debug menu is accessible in production.** Guard it behind debug-only source or configuration and verify the release artifact.

## Solved coding challenge: release gate checklist function

```kotlin
data class ReleaseCheck(val name: String, val passed: Boolean)

fun releaseReady(checks: List<ReleaseCheck>): Boolean =
    checks.isNotEmpty() && checks.all { it.passed }

val checks = listOf(
    ReleaseCheck("production endpoint configured", true),
    ReleaseCheck("debug features removed", true),
    ReleaseCheck("upgrade path tested", true)
)
check(releaseReady(checks))
```

This small function demonstrates an all-checks gate. A real release process should use automated build checks, code review, device testing, and secure signing controls rather than relying only on a local Boolean list.

## Chapter recap

A release requires more than compiling. Verify configuration, versioning, upgrade behavior, privacy, accessibility, security, and the final signed artifact before distribution.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
