# Chapter 066 - Secure Network Requests and App Secrets

An Android app sends data across networks and may communicate with services that require authentication. Security is part of the whole data path: transport, identity, storage, logging, and server authorization.

## Protect data in transit

Use HTTPS for network traffic so data is encrypted between the app and the server and the server identity can be verified. Do not disable certificate validation in release builds. A custom trust configuration should only be added for a carefully managed use case.

Avoid sending sensitive values in URL query parameters. URLs are commonly recorded in logs and monitoring systems. Put credentials in appropriate headers or request bodies according to the service's authentication design.

## Never embed a durable secret in the app

Anything packaged in an APK can eventually be inspected. Obfuscation may increase effort, but it does not make a client-side API key or password truly secret. Put privileged credentials on a trusted backend. For public client identifiers, restrict their use where possible and monitor abuse.

## Store user tokens carefully

- Request the minimum permission and token scope needed.
- Keep short-lived access tokens when the service supports refresh flows.
- Store sensitive tokens using platform-protected storage backed by Android Keystore where appropriate.
- Never commit real secrets to source control or print them in logs.
- Clear credentials on sign-out and handle revoked or expired tokens.

Encrypted local storage does not fix a compromised device or insecure server design. Threat-model what data you keep and how long it must remain.

## Authentication and authorization are different

Authentication answers “Who is making this request?” Authorization answers “May this identity perform this operation?” The server must enforce authorization for every protected resource. Hiding a button in the app is not an access-control mechanism.

## Safe logging

Log enough information to diagnose failures, such as a request correlation ID or error category. Do not log passwords, authorization headers, session tokens, personal records, or full payment details. Sanitize server-provided text before placing it in logs.

## Certificate pinning considerations

Pinning can reduce exposure to certain certificate authority compromises, but it adds operational risk. Incorrect pins can block legitimate certificate rotation and strand users on old app versions. Only use it with a planned backup strategy and tested key rotation. Standard platform certificate validation is essential regardless.

## Questions with answers

1. **Does hiding a key in a mobile app make it secret?** No. A determined person can inspect the packaged app.
2. **Where should a privileged service credential live?** On a trusted server, not in the app package.
3. **Who must enforce access to a user's record?** The server must check authorization on each protected request.
4. **What should never appear in production logs?** Passwords, tokens, and sensitive personal or financial data.
5. **Why can certificate pinning cause availability problems?** A pin change or certificate rotation can break connectivity if the app does not have a tested update strategy.

## Solved exercises

1. **A mobile app contains an admin password in a build constant. Is this safe?** No. Move the privileged operation behind a server that protects the credential.
2. **A user has a valid login but requests another user's private record. What must happen?** The server checks ownership or role and denies access when unauthorized.
3. **A debug interceptor logs every request header. What should release configuration do?** Remove or redact authorization and sensitive headers.
4. **The app uses HTTPS but accepts every certificate. Is the connection secure?** No. Disabling certificate validation removes the server identity check.

## Solved coding challenge: redact sensitive headers

```kotlin
fun safeHeaders(headers: Map<String, String>): Map<String, String> =
    headers.mapValues { (name, value) ->
        if (name.equals("Authorization", ignoreCase = true) ||
            name.equals("Cookie", ignoreCase = true)) {
            "<redacted>"
        } else {
            value
        }
    }
```

This protects common credentials in diagnostics. A production logger should also avoid sensitive query strings and body fields, and it should use an allowlist when practical.

## Chapter recap

Use verified HTTPS, keep privileged secrets server-side, protect tokens, enforce authorization on the server, and redact logs. Treat mobile clients as inspectable and plan security across the full request lifecycle.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
