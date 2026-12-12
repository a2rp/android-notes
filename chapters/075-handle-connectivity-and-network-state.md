# Chapter 075 - Handle Connectivity and Network State

Apps can adapt their behavior when the network changes, but a connectivity signal is only a hint. A device can be connected to Wi-Fi without reaching the internet, or the server can be unavailable while general connectivity works.

## Check current network capability

```kotlin
fun hasValidatedInternet(manager: ConnectivityManager): Boolean {
    val network = manager.activeNetwork ?: return false
    val capabilities = manager.getNetworkCapabilities(network) ?: return false
    return capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) &&
        capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED)
}
```

`INTERNET` indicates a network claims internet capability. `VALIDATED` indicates Android successfully checked connectivity at that time. Neither guarantees that a specific service will respond.

## Observe changes

Use `ConnectivityManager.NetworkCallback` to observe availability and capability changes. Register the callback with a clear lifecycle owner and unregister it when no longer needed. Avoid starting repeated expensive requests on every callback event.

A network callback is useful for updating an offline indicator or deciding whether to attempt a queued sync. The actual HTTP request still needs error handling because the state can change between checking and connecting.

## Design for flaky networks

- Time out requests and provide a retry action.
- Queue suitable user actions for later sync.
- Avoid blocking the screen while waiting for network.
- Use local cached content where it makes sense.
- Handle metered connections and large transfers thoughtfully.
- Do not assume Wi-Fi is always faster or secure.

## Connectivity and security

Do not switch to insecure transport just because a connection is unreliable. Avoid automatically sending sensitive data over networks without verified secure transport. Public Wi-Fi status does not tell the app whether the network is trustworthy.

## Questions with answers

1. **Does Wi-Fi connected mean a server is reachable?** No. It only describes the local network connection.
2. **What does a validated network capability help indicate?** Android recently detected general internet access.
3. **Can the network disappear after a check?** Yes. Always handle request failures.
4. **What should happen to a suitable offline action?** It can be queued and retried later, with clear UI feedback.
5. **Should network callbacks be registered forever?** No. Give them an owner and unregister when the feature ends.

## Solved exercises

1. **The device reports Wi-Fi but API calls fail.** Show a request/server error and offer retry; do not assume connectivity proves the API is reachable.
2. **The screen needs an offline banner.** Observe network changes, but treat it as a hint and still handle failed API requests.
3. **A large sync is queued on a metered connection.** Consider a suitable WorkManager constraint or user preference before transferring.
4. **Callback continues after the screen is closed.** Unregister it or scope it to an application-level owner only when truly needed globally.

## Solved coding challenge: simple connectivity state

```kotlin
sealed interface ConnectionState {
    data object Unknown : ConnectionState
    data object OnlineHint : ConnectionState
    data object OfflineHint : ConnectionState
}

fun mapCapabilities(caps: NetworkCapabilities?): ConnectionState {
    if (caps == null) return ConnectionState.OfflineHint
    val validated = caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED)
    return if (validated) ConnectionState.OnlineHint else ConnectionState.OfflineHint
}
```

The word “Hint” is deliberate: even a validated network does not promise that the app's particular server works. Use actual request outcomes as the final signal for API success.

## Chapter recap

Connectivity APIs help the app react to network changes, but they cannot guarantee a particular server is reachable. Treat them as hints, scope callbacks, and design requests, caching, and retries for interruptions.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
