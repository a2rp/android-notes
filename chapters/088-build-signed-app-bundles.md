# Chapter 088 - Build Signed App Bundles

Android verifies app updates using signing identity. A signed release artifact proves integrity and allows compatible updates. Protect the signing key and credentials because losing or exposing them can prevent trusted releases or allow unauthorized builds.

## Debug and release signing

Development builds often use a debug key managed by the build system. A release uses a production signing key. Never distribute a debug-signed build as the official release and never commit the production keystore or passwords to source control.

## Store credentials securely

Use a protected CI secret store or a secure local password manager. Keep credentials out of Gradle files committed to Git. Restrict access to people and systems that need to produce releases, and maintain a recovery and rotation plan.

A Gradle signing configuration can read protected values from environment variables or another untracked secure configuration source. Do not print those values during builds.

## Create a release bundle

In Android Studio, choose the signed bundle or APK generation flow, select the release variant, and provide the signing configuration securely. A typical Gradle project can also build an app bundle using the wrapper task for the release bundle. Verify the generated artifact location and inspect its version and package identity before upload.

## Verify before distribution

- Confirm the artifact is signed with the intended key.
- Check package name, version code, version name, and release variant.
- Test install and upgrade on a clean device or emulator.
- Ensure no debug endpoint or test feature is enabled.
- Archive the artifact and record the release commit and build metadata securely.

## Signing key safety

Back up signing materials securely with access controls. Do not send keystore files in chat, email, or public repositories. If a key is compromised, follow the platform's supported key-upgrade or recovery process for the distribution channel.

## Questions with answers

1. **Why sign an app?** Signing establishes artifact integrity and release identity.
2. **Can the production keystore be committed to Git?** No. Keep it out of source control.
3. **What is the difference between a debug and release signing key?** Debug keys are for development; the release key identifies official distributed builds.
4. **What should be checked before upload?** Signature, package identity, version, variant, and install/upgrade behavior.
5. **Why preserve secure backups?** Loss of signing material can complicate or block future updates, depending on the distribution system.

## Solved exercises

1. **A CI log prints the keystore password.** Remove the logging, rotate the exposed credential, and review access history.
2. **A new bundle has the wrong application ID.** Correct the release configuration and regenerate and retest the artifact.
3. **The keystore is saved in the public repository.** Remove it from the repository history where feasible, revoke or replace the compromised key through the supported process, and rotate credentials.
4. **A signed artifact only tested on the developer's phone.** Add clean-install and upgrade tests on representative devices/configurations.

## Solved coding challenge: guard signing configuration

```kotlin
val releaseStorePath = providers.environmentVariable("ANDROID_RELEASE_STORE_FILE")
val releaseStorePassword = providers.environmentVariable("ANDROID_RELEASE_STORE_PASSWORD")

if (releaseStorePath.isPresent && releaseStorePassword.isPresent) {
    // Configure the release signing block using protected values.
} else {
    throw GradleException("Release signing secrets are not configured")
}
```

Use a complete secure configuration for the alias and key password as well. The snippet shows the validation idea; never provide real credentials as example values or print them in task output.

## Chapter recap

Sign release artifacts with a protected production identity. Keep keys and passwords out of source control, verify the artifact metadata and signature, and test installation and upgrades before distribution.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
