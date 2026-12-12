# Chapter 093 - Handle App Configuration for Build Variants

Android build variants combine a build type with product flavors. They let one codebase produce different configurations, such as debug and release builds or free and paid editions.

## Build types and product flavors

- **Build type:** describes how the app is built, commonly `debug` or `release`.
- **Product flavor:** describes a product variation, such as `demo` and `full`.
- **Variant:** a combination such as `demoDebug` or `fullRelease`.

Use variants for legitimate configuration differences. Do not use them to hide security-sensitive credentials in the client.

## Configure per variant

A build can provide different application IDs, labels, or non-secret API base configuration. For example, debug might point to a test service and release to production. Verify the final merged manifest and generated constants for each variant.

```kotlin
android {
    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
            versionNameSuffix = "-debug"
        }
        release {
            isMinifyEnabled = true
        }
    }
}
```

Exact Gradle DSL syntax can vary with plugin versions. Treat this as a structural example and compile it with the project's configured Android Gradle Plugin.

## Keep secrets out of configuration

A URL or public feature flag may be build configuration. A password, signing key, or privileged API credential is a secret and must not be embedded in the app. Use a backend for privileged operations and protected secret stores for release signing credentials.

## Test every important variant

Run build and tests for the variants you distribute. A feature can work in debug and fail in release because of minification, manifest merging, or different endpoints. Verify package IDs, permissions, logging, signing, and API configuration.

## Questions with answers

1. **What is a build type?** A build configuration such as debug or release.
2. **What is a product flavor?** A variation of the app's product configuration.
3. **What is `demoRelease`?** A variant formed from the demo flavor and release build type.
4. **Can a build variant safely embed an admin secret?** No. The secret would be extractable from the app.
5. **Why inspect merged manifests?** Different source sets and libraries can contribute component declarations and permissions.

## Solved exercises

1. **Debug needs a test application ID suffix.** Configure a debug build type suffix and confirm the installed package name.
2. **Release contains verbose test logs.** Restrict debug-only behavior to debug source/configuration and inspect the release artifact.
3. **The same endpoint is accidentally used for staging and production.** Define explicit non-secret per-variant endpoints and verify the built configuration.
4. **A product flavor changes login behavior.** Add tests for that flavor and its release combination.

## Solved coding challenge: identify a safe variant setting

```kotlin
fun endpointFor(buildType: String): String = when (buildType) {
    "debug" -> "test-service"
    "release" -> "production-service"
    else -> error("Unknown build type: $buildType")
}
```

These placeholder names illustrate selecting non-secret endpoint configuration. Real credentials must not be returned from such a function. Verify the selected value in each built variant's configuration.

## Chapter recap

Use build types and flavors to produce controlled app variations. Keep endpoint and feature configuration explicit, secrets outside the client, and test each variant you intend to ship.


## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
