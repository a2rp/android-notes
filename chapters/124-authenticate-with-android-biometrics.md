# Chapter 124 - Authenticate with Android Biometrics

Biometric authentication lets a person confirm their identity with a supported face, fingerprint, or other enrolled biometric. Android's `BiometricPrompt` provides a system-managed interface. The app receives a success or failure result, not the user's biometric image or template.

## Decide when biometrics fit

Biometrics are useful for unlocking a local app feature or authorizing a sensitive action. They do not replace server authentication, account recovery, or authorization checks. A person may have no enrolled biometric, may disable biometrics, or may choose a device credential fallback.

Use the AndroidX Biometric library for a consistent prompt API across supported versions. Check whether the requested authenticator types are available before presenting the prompt. Explain why authentication is needed and provide an appropriate alternative when product policy allows one.

## Show a system prompt

Create the prompt with a main-thread executor and a callback. Keep the callback focused on updating app state. A successful prompt means the system accepted the requested local authentication, not that a backend has authorized every operation.

```kotlin
val promptInfo = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Confirm it's you")
    .setSubtitle("Unlock your saved items")
    .setAllowedAuthenticators(
        BiometricManager.Authenticators.BIOMETRIC_STRONG or
            BiometricManager.Authenticators.DEVICE_CREDENTIAL
    )
    .build()

val prompt = BiometricPrompt(
    this,
    ContextCompat.getMainExecutor(this),
    object : BiometricPrompt.AuthenticationCallback() {
        override fun onAuthenticationSucceeded(
            result: BiometricPrompt.AuthenticationResult
        ) {
            unlockLocalFeature()
        }

        override fun onAuthenticationError(code: Int, message: CharSequence) {
            showAuthenticationMessage(message.toString())
        }
    }
)

prompt.authenticate(promptInfo)
```

This example uses the AndroidX Biometric API. Ensure the chosen authenticator combination is supported by the app's minimum platform and library versions. Do not reveal sensitive content before the callback succeeds.

## Protect cryptographic operations

For some sensitive local operations, use a key stored in Android Keystore and require user authentication for its use. A `BiometricPrompt` can authenticate with a `CryptoObject` that wraps a cipher, signature, or MAC operation. This ties authorization to the cryptographic operation instead of relying only on a boolean flag in app memory.

Do not store a reusable “biometric passed” value in preferences. A stale flag can continue granting access after the user leaves the screen or the app process changes. Keep authentication state narrow in purpose and duration.

## Handle outcomes clearly

The user can succeed, fail, cancel, lock out, or encounter a device error. Distinguish recoverable cancellation from a configuration or hardware problem. Avoid repeatedly reopening the prompt without a user action. Do not treat a failed biometric as proof of malicious behavior.

## Questions with answers

1. **Does the app receive a fingerprint image?** No. The operating system handles biometric data and reports an authentication outcome.
2. **Does biometric success replace server login?** No. It can unlock a local capability, while the server still decides account access and permissions.
3. **Why avoid storing a permanent success flag?** It can outlive the authentication context and incorrectly grant access later.
4. **What is a CryptoObject useful for?** It associates authentication with using a protected cryptographic operation or key.
5. **What should happen when no biometric is enrolled?** Follow the product's safe fallback policy, such as device credential or account reauthentication.

## Solved exercises

1. **The app sets `authenticated = true` in preferences after one successful prompt.** Remove the persistent flag. Keep the authorization scoped to the current operation or protect the operation with a Keystore key.
2. **A successful local prompt reveals a user's cloud data without checking the session.** Validate the account session and server authorization before accessing protected remote data.
3. **The prompt reappears immediately after cancellation.** Respect cancellation and wait for a deliberate user retry or a new protected action.
4. **The app permanently blocks users without biometric hardware.** Provide a supported fallback consistent with the feature's security requirements.

## Solved coding challenge: gate a one-time local action

Model the result so only a successful callback triggers the protected action.

```kotlin
sealed interface UnlockResult {
    data object Success : UnlockResult
    data class Failure(val reason: String) : UnlockResult
}

fun handleUnlock(result: UnlockResult, action: () -> Unit) {
    when (result) {
        UnlockResult.Success -> action()
        is UnlockResult.Failure -> Unit
    }
}
```

In an app, keep the action close to the successful authentication callback and avoid persisting a broad unlocked state. For cryptographic secrets, use a Keystore-backed design rather than this simple control-flow model.

## Chapter recap

`BiometricPrompt` provides system-managed local authentication. Keep protected actions scoped, handle cancellation and fallback, never persist a permanent success flag, and use Keystore-backed cryptographic operations when the security design requires them.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
