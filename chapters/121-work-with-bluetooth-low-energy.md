# Chapter 121 - Work with Bluetooth Low Energy

Bluetooth Low Energy (BLE) lets nearby devices exchange small amounts of data while using little power. Android apps commonly use BLE to discover a user's accessory, connect to it, and read or write characteristics through the Generic Attribute Profile (GATT).

## Understand the BLE roles

A **peripheral** advertises services and characteristics. A phone acting as a **central** scans for advertisements and initiates a connection. A GATT server exposes services, and a GATT client discovers and uses them. A characteristic has a value and may support read, write, notification, or indication operations.

BLE is not a general replacement for internet networking. Connections are nearby, may disconnect, and require handling changing radio conditions. Use the device's documented service and characteristic UUIDs. Do not guess UUIDs or assume every accessory implements identical behavior.

## Request the right permissions

Bluetooth permission requirements vary by Android version and operation. Recent Android versions use runtime permissions such as `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT`; older versions may require location permission for scanning. Declare permissions for the app's supported API range and request them in context. Explain why the feature needs access and handle denial without crashing.

Never request broad location access just to avoid learning the platform's Bluetooth permission model. The exact manifest flags and permission flow should match the app's minimum and target SDK versions.

## Scan only when needed

Ask the user to start discovery, scan for a limited period, and stop when a matching device is found or the screen leaves the active state. Filter by service UUID where possible rather than listing every nearby device. Avoid keeping scans running in the background without a clear feature and platform-compliant design.

```kotlin
fun startDeviceScan(
    scanner: BluetoothLeScanner,
    callback: ScanCallback,
    serviceUuid: UUID
) {
    val filter = ScanFilter.Builder()
        .setServiceUuid(ParcelUuid(serviceUuid))
        .build()

    val settings = ScanSettings.Builder()
        .setScanMode(ScanSettings.SCAN_MODE_LOW_POWER)
        .build()

    scanner.startScan(listOf(filter), settings, callback)
}
```

Call `stopScan` when discovery ends, the screen is no longer active, permission is revoked, or the app no longer needs results. In real code, check permission before invoking scanner methods and handle platform errors.

## Connect and use GATT

After the user selects a device, connect with `connectGatt`, discover services after connection, and then perform supported characteristic operations. GATT operations are asynchronous. Track their callbacks and issue operations in a controlled sequence because the client should not treat them as immediate function results.

```kotlin
override fun onConnectionStateChange(
    gatt: BluetoothGatt,
    status: Int,
    newState: Int
) {
    if (status == BluetoothGatt.GATT_SUCCESS &&
        newState == BluetoothProfile.STATE_CONNECTED
    ) {
        gatt.discoverServices()
    } else {
        gatt.close()
        showDisconnectedState()
    }
}
```

This callback is illustrative. A production client should coordinate GATT callbacks with screen state, expose connection state as observable data, and close resources on disconnect and when no longer needed.

## Protect the user and the connection

Pair only when the device feature requires it. Do not send private data to an unverified device. Show the selected device identity and request a deliberate user action before sensitive writes. Treat received bytes as untrusted input, validate length and format, and avoid logging personal or secret values.

## Questions with answers

1. **What does a BLE central usually do?** It scans for peripherals and initiates a connection.
2. **What is a GATT characteristic?** A typed data value within a service that may allow read, write, or subscription operations.
3. **Why stop scanning after discovery?** It reduces radio and battery use and avoids unnecessary collection of nearby device information.
4. **Are GATT operations synchronous?** No. They complete through callbacks or equivalent asynchronous APIs.
5. **What should happen if permission is denied?** Explain the limitation and keep the rest of the app usable, with a clear way to retry if appropriate.

## Solved exercises

1. **A scan continues after the user navigates away.** Stop scanning when the owning screen or feature is no longer active, and make cleanup safe to call more than once.
2. **The app writes a command immediately after calling `writeCharacteristic`.** Wait for the operation callback before starting another dependent operation.
3. **The app logs every received packet including user identifiers.** Remove sensitive payload logging, or log only safe metadata in development builds.
4. **The app crashes when Bluetooth is disabled.** Check adapter state, show a clear request or explanation, and handle the unavailable state without invoking scan or connection methods.

## Solved coding challenge: parse a safe device reading

Suppose a device sends a one-byte unsigned battery percentage. Reject malformed input and values outside the expected range.

```kotlin
fun parseBatteryPercent(bytes: ByteArray): Int? {
    if (bytes.size != 1) return null
    val value = bytes[0].toInt() and 0xFF
    return value.takeIf { it in 0..100 }
}
```

The bit mask converts Kotlin's signed `Byte` to an integer from 0 through 255. A one-byte payload of `0x50` becomes 80. A two-byte payload or a value of 150 is rejected.

## Chapter recap

BLE apps discover nearby peripherals, connect through GATT, and exchange small asynchronous messages. Request version-appropriate permissions, limit scans, manage connection resources, validate received data, and make sensitive actions explicit.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
