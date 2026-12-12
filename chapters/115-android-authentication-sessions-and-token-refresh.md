# Chapter 115 - Manage Authentication, Sessions, and Token Refresh

Authentication establishes who a user is. Authorization determines what that user can access. An Android client participates in sign-in, but a trusted server must enforce access to protected data and actions.

## Use a trusted sign-in flow

For identity providers, use the supported authorization flow for native apps. Do not collect a provider password in a custom form. Authorization Code with PKCE is a common pattern for public clients because the app cannot safely keep a client secret.

The app receives tokens after the identity flow completes. Treat those tokens as credentials: do not log, share, or place them in URLs.

## Access and refresh tokens

An access token is usually short-lived and sent with authorized API requests. A refresh token can obtain a new access token and is more sensitive because it may live longer. Follow the service's rotation and revocation rules.

```kotlin
class AuthenticatedApi(
    private val tokenStore: TokenStore,
    private val client: HttpClient
) {
    suspend fun loadProfile(): Profile {
        val token = tokenStore.accessToken() ?: throw SignInRequired()
        return client.getProfile("Bearer $token")
    }
}
```

A real HTTP client should attach credentials through a controlled interceptor or authenticator and avoid logging authorization headers.

## Handle expiration and concurrent refresh

When a server reports an expired access token, refresh through a single coordinated operation. If multiple requests refresh simultaneously, they can invalidate each other's rotating tokens. Serialize refresh, update stored credentials atomically, then retry only safe requests.

If refresh fails or the account is revoked, clear session state and require sign-in again. Do not loop indefinitely.

## Sign-out

Sign-out should stop user-specific work, clear tokens, clear account-scoped caches as required, and return navigation to a signed-out state. Server-side token revocation may also be needed. Deleting local state alone does not invalidate a stolen token.

## Session boundaries

- Store tokens using suitable platform-backed protection.
- Keep token scopes narrow and lifetimes limited where supported.
- Validate authentication on the server for every protected action.
- Avoid putting sensitive account information in saved state or logs.
- Handle account switching so data from one user is not shown to another.

## Questions with answers

1. **What is authentication?** Establishing the identity associated with a session.
2. **Who enforces authorization for a remote record?** The server that controls the record.
3. **Why use PKCE for native sign-in?** A mobile app is a public client and cannot safely protect a static client secret.
4. **What should the app do when token refresh is rejected?** Clear or invalidate the local session and require the user to sign in again.
5. **Why coordinate token refresh?** Multiple simultaneous refresh attempts can race, especially when tokens rotate.

## Solved exercises

1. **A sign-in provider password is sent to the app's backend from a custom form.** Replace that design with a supported native authorization flow.
2. **The app receives an unauthorized response.** Attempt a controlled refresh if the failure indicates expiration, then retry a safe request once; otherwise sign out or show an error.
3. **User A signs out and User B signs in, but old records remain visible.** Clear or re-scope caches and ensure every query is filtered by the active account.
4. **A token appears in a crash report.** Redact it, rotate or revoke it, and review logging configuration.

## Solved coding challenge: single-flight refresh concept

```kotlin
class SessionManager(private val store: TokenStore, private val authApi: AuthApi) {
    private val mutex = Mutex()

    suspend fun validAccessToken(): String = mutex.withLock {
        val current = store.accessToken() ?: throw SignInRequired()
        if (!store.isExpiredSoon()) return current

        val refresh = store.refreshToken() ?: throw SignInRequired()
        val updated = authApi.refresh(refresh)
        store.saveTokens(updated.accessToken, updated.refreshToken)
        updated.accessToken
    }
}
```

The mutex allows only one refresh operation at a time within this manager. Production code must handle cross-process behavior, refresh failures, server rotation semantics, secure storage, and cancellation correctly.

## Chapter recap

Use supported sign-in flows, treat tokens as secrets, coordinate refresh, and clear session state deliberately. Authentication in the client is not a replacement for server-side authorization.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
