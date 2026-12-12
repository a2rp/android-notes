# Chapter 130 - Automate Android Builds with CI

Continuous integration (CI) runs repeatable checks when code changes. A continuous delivery pipeline can also prepare a signed release artifact for review. Automation catches build and test failures early, but it does not replace careful review of permissions, signing, and release configuration.

## Choose useful pipeline checks

A beginner Android pipeline can run, in order:

1. Gradle build and dependency resolution.
2. Unit tests.
3. Lint and static analysis.
4. Instrumentation tests on an emulator when the pipeline supports it.
5. A debug APK or app bundle artifact for inspection.

Keep the first pipeline fast enough that contributors will use it. Add expensive device matrices or performance benchmarks after the basic build is reliable.

## Example workflow

The following workflow uses a hosted Linux runner and assumes the repository includes the Gradle wrapper. Use current supported action versions and JDK versions that match the Android Gradle Plugin used by the project.

```yaml
name: Android CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
      - name: Run unit tests and lint
        run: ./gradlew testDebugUnitTest lintDebug
      - name: Build debug app
        run: ./gradlew assembleDebug
      - name: Upload debug APK
        uses: actions/upload-artifact@v4
        with:
          name: debug-apk
          path: app/build/outputs/apk/debug/*.apk
```

Adapt task names to the project's flavors and modules. On Windows runners, use the Gradle wrapper batch file. Keep workflow permissions limited to what each job needs.

## Manage build inputs and secrets

Commit the Gradle wrapper and source-controlled build configuration so CI uses the same build tool. Do not commit signing keystores, passwords, service account keys, or private API credentials. Use the CI platform's encrypted secret store and expose a secret only to the job that requires it.

For pull requests from untrusted forks, do not make signing secrets available. Build an unsigned debug variant for review. Keep release signing in a protected workflow with explicit branch or environment approvals.

## Cache carefully and keep artifacts identifiable

Build caches can save time, but cache keys should reflect Gradle and dependency inputs. Do not cache secret files. Upload artifacts with a useful name and a limited retention period. Include the commit or build identifier so reviewers can tell which code produced an APK.

## Questions with answers

1. **What is the first valuable CI check for an Android project?** Run the Gradle build, unit tests, and lint on each proposed change.
2. **Should a pull request from an unknown fork receive the release keystore?** No. Build an unsigned artifact and keep secrets unavailable to untrusted code.
3. **Why commit the Gradle wrapper?** It gives developers and CI a consistent entry point to the intended Gradle version.
4. **What is a CI artifact?** A build output, such as an APK, uploaded for inspection or later pipeline steps.
5. **Does a green pipeline guarantee a safe release?** No. It signals that configured checks passed; release review and security controls are still needed.

## Solved exercises

1. **Every pull request can read the production signing password.** Remove the secret from the general verification job and restrict it to a protected release environment.
2. **CI succeeds locally but fails in the hosted runner because someone used system Gradle.** Use the committed Gradle wrapper and align the JDK with the project.
3. **The uploaded APK cannot be traced to a commit.** Include the commit SHA in the artifact name or build metadata.
4. **A cache restores a stale build output and hides a dependency change.** Cache Gradle's supported dependency/build caches with keys based on wrapper and dependency files, and ensure clean verification remains possible.

## Solved coding challenge: select verification tasks

Write a Gradle task command for a simple app module that runs unit tests and lint before assembling a debug APK.

```bash
./gradlew testDebugUnitTest lintDebug assembleDebug
```

If the project has product flavors, use the matching variant tasks, such as `testDemoDebugUnitTest` and `assembleDemoDebug`. Confirm task names with the project's Gradle task listing rather than guessing.

## Chapter recap

CI makes Android builds and checks repeatable. Run tests and lint on changes, use the Gradle wrapper, keep signing secrets away from untrusted pull requests, and upload traceable artifacts for review.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
