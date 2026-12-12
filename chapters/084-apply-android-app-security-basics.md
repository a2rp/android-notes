# Chapter 084 - Apply Android App Security Basics

Security protects user data and app behavior from misuse. Start with least privilege: each component, permission, and stored value should have only the access it needs.

## Protect component boundaries

- Export only Activities, services, or receivers that must accept outside calls.
- Validate every incoming Intent and deep link.
- Use explicit intents for internal destinations.
- Require appropriate permissions for sensitive provider or service operations.
- Do not treat a hidden UI control as authorization.

## Protect data

- Keep secrets out of source files, assets, and logs.
- Use platform-protected storage for sensitive credentials where needed.
- Encrypt network traffic with verified HTTPS.
- Minimize retained personal data and define a deletion path.
- Use backup rules thoughtfully so sensitive files are not copied unexpectedly.

## Validate input and output

Treat user input, intents, files, and server responses as untrusted. Validate types, bounds, formats, and business rules. Escape or safely render content so untrusted strings are not interpreted as executable markup or commands.

## Dependencies and release configuration

Use maintained dependencies, review updates, and remove libraries that are no longer needed. Keep debug-only logging and test endpoints out of release builds. Sign release artifacts securely and protect signing credentials.

## Threat modeling basics

For each feature ask:

1. What data is valuable or sensitive?
2. Who might access or modify it?
3. Where does the data enter, travel, and persist?
4. What is the impact if this control fails?
5. What is the simplest control that reduces the risk?

Security is layered. A single obfuscation step or permission prompt cannot protect an unsafe server or leaked credential.

## Questions with answers

1. **What does least privilege mean?** Give a component or user only the access needed for its task.
2. **Are Intent extras trusted?** No. Validate incoming data and enforce authorization.
3. **Does app obfuscation protect a hard-coded password?** No. A packaged secret can be extracted.
4. **Who authorizes access to remote user records?** The server must check identity and permissions.
5. **What is a threat model?** A structured way to identify valuable assets, threats, and safeguards.

## Solved exercises

1. **A non-exported internal Activity receives a crafted link from another app.** It should not be reachable externally, but still validate internal inputs and use appropriate access checks.
2. **A debug build logs full API responses containing private profile data.** Remove or redact those logs and review retention of existing logs.
3. **A release build contains a test server address.** Use build variants/configuration and verify the release endpoint before signing.
4. **A file stores a refresh token in plain text.** Move it to suitable protected storage and design token rotation/revocation.

## Solved coding challenge: validate an incoming record ID

```kotlin
fun safeRecordId(intent: Intent): Long? {
    val value = intent.getLongExtra("recordId", -1L)
    return value.takeIf { it > 0L }
}

suspend fun loadAuthorizedRecord(id: Long, repository: RecordRepository): Record? {
    require(id > 0)
    return repository.findRecordVisibleToCurrentUser(id)
}
```

Input validation rejects invalid IDs, while the repository/server authorization still decides whether the current user may read the record. Validation alone is not access control.

## Chapter recap

Apply least privilege at component and data boundaries. Validate untrusted input, protect credentials and logs, verify release configuration, and enforce authorization where the data is controlled.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
