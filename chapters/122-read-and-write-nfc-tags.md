# Chapter 122 - Read and Write NFC Tags

Near Field Communication (NFC) exchanges small amounts of information when a compatible device or tag is held close to the phone. Common uses include reading an information tag, starting an in-app flow, or exchanging a small NDEF message. NFC has a short range, but tag data should still be treated as untrusted input.

## Check device support

Not every Android device has NFC, and NFC may be disabled by the user. Check for the NFC feature and adapter availability before presenting the feature. If it is unavailable, provide a useful fallback such as manual entry or a QR code.

```kotlin
fun nfcAvailable(context: Context): Boolean {
    val adapter = NfcAdapter.getDefaultAdapter(context)
    return adapter != null && adapter.isEnabled
}
```

This check is only an availability hint. Recheck at the point of use and handle a missing adapter or disabled NFC gracefully.

## Understand NDEF messages

NDEF is a common format for records on NFC tags. A message contains one or more records, each with a type and payload. Android can dispatch tag discovery to an Activity based on its intent filters, or an active screen can use reader mode while it is visible.

Declare NFC hardware as optional if the whole app can function without it. Add an NFC intent filter only when the app has a clear action for the tag types it supports. Keep the app usable when the device or tag format is not supported.

## Read a tag in an active screen

Reader mode lets an Activity handle nearby tags while it is in the foreground. The implementation needs lifecycle cleanup and permission-free hardware availability checks.

```kotlin
class ScanActivity : AppCompatActivity(), NfcAdapter.ReaderCallback {
    private var adapter: NfcAdapter? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        adapter = NfcAdapter.getDefaultAdapter(this)
    }

    override fun onResume() {
        super.onResume()
        adapter?.enableReaderMode(
            this,
            this,
            NfcAdapter.FLAG_READER_NFC_A or NfcAdapter.FLAG_READER_NFC_B,
            null
        )
    }

    override fun onPause() {
        adapter?.disableReaderMode(this)
        super.onPause()
    }

    override fun onTagDiscovered(tag: Tag) {
        val technologies = tag.techList.toList()
        runOnUiThread { showTagTechnologies(technologies) }
    }
}
```

The callback runs away from the main thread in common implementations. Keep UI updates on the main thread and perform tag I/O with appropriate threading. Real apps should also check for a null adapter and disabled NFC before enabling reader mode.

## Validate before acting

Read the tag record, validate its record type, payload size, and allowed scheme, then show the user what will happen. Do not automatically open arbitrary URLs, execute commands, or treat a tag identifier as proof of identity. Anyone may be able to replace or copy a tag.

```kotlin
fun safeHttpsUrl(raw: String): Uri? {
    val uri = runCatching { Uri.parse(raw) }.getOrNull() ?: return null
    if (uri.scheme != "https") return null
    if (uri.host.isNullOrBlank()) return null
    return uri
}
```

For an app-specific tag, prefer a narrow validated payload format with a version field rather than an unrestricted string.

## Write tags carefully

Writing changes physical media and may overwrite existing content. Explain the result, request a clear user action, check that the tag is writable and has enough capacity, and report failures. Do not write credentials, private tokens, or sensitive personal data to a tag.

## Questions with answers

1. **Does every Android phone support NFC?** No. Check hardware support and the current adapter state.
2. **Does a short NFC range make tag contents trustworthy?** No. Tags can be replaced or copied, so validate the content.
3. **When should reader mode be enabled?** While the relevant screen is active, with cleanup when it pauses or no longer needs scanning.
4. **What should happen after reading a URL tag?** Validate the scheme and host, then show an understandable confirmation before navigation when appropriate.
5. **Why ask before writing a tag?** Writing can replace physical data and may not be reversible.

## Solved exercises

1. **An app opens any URL read from a tag immediately.** Parse and validate the URL, allow only expected schemes and destinations, and ask the user before opening it.
2. **Reader mode stays enabled while the Activity is hidden.** Disable it when the screen pauses and enable it again when the screen resumes if needed.
3. **A tag contains a 2 MB payload but the feature only expects a short identifier.** Reject the oversized payload before parsing it and display a safe error.
4. **A writing flow silently replaces the tag's existing record.** Inspect the tag, explain what will be replaced, request confirmation, and handle read-only or full tags.

## Solved coding challenge: validate a compact tag code

Accept a tag code only when it contains 6 to 24 ASCII letters, digits, or hyphens.

```kotlin
fun isValidTagCode(value: String): Boolean {
    return value.length in 6..24 &&
        value.all { it in 'A'..'Z' || it in 'a'..'z' ||
            it in '0'..'9' || it == '-' }
}
```

This rejects whitespace, control characters, and unexpected markup. After validation, still check that the code refers to an item the signed-in user may access.

## Chapter recap

NFC enables close-range tag interactions. Check hardware and adapter state, manage reader mode with lifecycle, validate all tag data, confirm writes, and provide a fallback for unsupported devices.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
