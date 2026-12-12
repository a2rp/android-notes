# Chapter 131 - Shrink and Check Android Release Builds

Android release builds can use R8 to optimize code, remove unreachable code, and obfuscate names. Resource shrinking can remove resources that are not referenced. These tools reduce package size and can make casual inspection harder, but obfuscation is not a substitute for protecting secrets or securing data.

## Enable optimization for release

In the app module's Gradle configuration, enable code minification for the release build type and provide the project's R8 rules file. Resource shrinking can also be enabled when supported by the project's Android Gradle Plugin configuration.

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

The exact DSL and compatibility depend on the Android Gradle Plugin version. Build and test a release variant after changing these settings.

## Add only justified keep rules

Reflection, serialization, JNI, and framework callbacks can make code appear unused to static analysis. Add narrow keep rules when a real release test demonstrates that code is removed incorrectly. Prefer library-provided consumer rules and supported serialization adapters over broad package-wide rules.

```pro
# Example only: keep a specific class whose name is accessed by reflection.
-keep class com.example.studyapp.plugins.PublicPlugin { *; }
```

Avoid blanket rules such as keeping every class in the app. They reduce optimization and can hide missing configuration. Explain why each custom rule exists and remove it if the design no longer needs it.

## Preserve mapping files

R8 mapping files translate obfuscated stack traces back to source names. Store the mapping file from every shipped release in a secure, access-controlled build artifact location. Keep it paired with the exact version code and artifact. Without the correct mapping, crash reports from an obfuscated build may be difficult to interpret.

Do not publish signing keys or mapping artifacts containing sensitive build details in an uncontrolled location. Mapping files are not signing credentials, but should still be retained with release provenance.

## Validate the release variant

The debug build may behave differently because it is not minified and may use different endpoints or flags. Test the actual release variant, including navigation, serialization, reflection paths, deep links, background work, and crash reporting. Review the merged manifest, permissions, app ID, version, signing configuration, and packaged resources.

## Questions with answers

1. **What does R8 do?** It optimizes and shrinks code and can obfuscate names for configured builds.
2. **Does obfuscation protect an API key embedded in the app?** No. Secrets shipped in an app can be extracted; keep server secrets on a trusted backend.
3. **Why keep the mapping file?** It deobfuscates stack traces for the exact release build.
4. **Should every class receive a keep rule?** No. Use narrow rules only for code that needs name or reachability preservation.
5. **Why test the release build instead of only debug?** Shrinking, optimization, resource removal, signing, and build flags can change runtime behavior.

## Solved exercises

1. **A minified release fails to deserialize a model.** Check the serializer's supported configuration and add the narrow required rule or generated adapter, then test the release variant.
2. **A crash report cannot be read because the mapping file was lost.** Add mapping-file retention to the release pipeline and associate each file with its exact artifact and version.
3. **A developer assumes obfuscation hides a hard-coded service password.** Remove the secret from the app and move privileged operations behind an authenticated server.
4. **A broad keep rule keeps the entire app unchanged.** Replace it with the smallest rule required by reflection or library behavior and document the reason.

## Solved coding challenge: verify a release artifact checklist

Create a simple release validation function that reports missing required checks.

```kotlin
data class ReleaseChecks(
    val testsPassed: Boolean,
    val releaseVariantBuilt: Boolean,
    val mappingArchived: Boolean,
    val manifestReviewed: Boolean
)

fun missingReleaseChecks(checks: ReleaseChecks): List<String> = buildList {
    if (!checks.testsPassed) add("tests")
    if (!checks.releaseVariantBuilt) add("release build")
    if (!checks.mappingArchived) add("mapping archive")
    if (!checks.manifestReviewed) add("manifest review")
}
```

An empty result means these checklist items are marked complete. It does not prove a release is safe or correct; reviewers must verify the evidence for each check.

## Chapter recap

R8 and resource shrinking improve release size and optimization when tested carefully. Keep rules narrow, preserve the exact mapping file, test the minified release variant, and never rely on obfuscation to hide secrets.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
