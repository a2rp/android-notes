# Chapter 030 - Request Permissions Responsibly

## Permissions protect user data and device capabilities

Permissions control access to sensitive data or device features, such as location, camera, microphone, and contacts. A permission is a user choice, not a promise that access will always be available. Users can deny or later revoke access.

Use the principle of least privilege: request the minimum access needed for the feature, at the time it is needed.

## Decide whether a permission is needed

Before adding a permission, ask:

1. Which user-facing feature needs this access?
2. Can the feature work using a narrower picker or another user-controlled mechanism?
3. Is the permission required only while the feature is in use?
4. What will the app do if the user says no?
5. Can the app explain the reason in plain language?

A flashlight feature does not need contacts. A manual city search does not need location. A user-selected photo may not require broad access to the entire photo library.

## Declare and request

Some permissions need to be declared in the manifest. Dangerous permissions also require a runtime request at the point of use. Exact requirements vary by permission and Android version, so follow the platform API contract for the capability.

Do not show a permission prompt immediately on first launch without context. First explain the feature benefit, then request access when the user starts that feature.

## Handle every result

The result can be granted, denied, or unavailable. Design a useful path for each case:

- **Granted**: continue with the feature.
- **Denied**: provide a manual or reduced-capability alternative when possible.
- **Denied permanently or repeatedly**: explain how the user can change app settings only if they choose.
- **Permission revoked later**: check again before accessing the capability.

Never crash or trap the user because permission was denied.

## Ask for access in context

A camera capture button is a clear point to explain camera use. A location-based nearby search is a clear point to explain location use. The prompt should be connected to the action the user initiated.

Avoid misleading language. Explain what data is used and why. Do not claim an optional permission is required for unrelated core features.

## Approximate and precise access

Some capabilities offer levels of precision or duration. Request only the level needed. A weather forecast may work with approximate location. A navigation feature may need more precision while active. Allow the user to choose among supported options.

## Store and transmit data carefully

Permission to access data does not automatically mean permission to collect or retain it indefinitely. Collect only needed information, protect it in transit and at rest, and explain retention and sharing in the app's user-facing privacy information.

## Questions with solved answers

### 1. Is permission guaranteed after the app requests it?

No. The user may deny it, revoke it later, or choose a more limited option.

### 2. When should an app request a sensitive permission?

At the moment the user tries to use the feature that needs it, with a clear explanation.

### 3. What should happen to unrelated features when access is denied?

They should remain usable where possible. The app should limit only the feature that depends on the permission.

### 4. Does permission to read data mean the app should retain it forever?

No. Access permission and data retention are separate questions. Keep and transmit only what is needed and expected.

### 5. What is least privilege?

Request and use the smallest scope of access that accomplishes the feature.

## Exercises with solutions

### Exercise 1: Photo selection

A user wants to attach one image to a profile. Should the app automatically request access to every photo?

**Solution:** Prefer a user-controlled photo picker or the narrowest supported access that allows choosing the intended image.

### Exercise 2: Location denial

A nearby events screen cannot access location. Provide a helpful alternative.

**Solution:** Let the user enter a city or postal area manually, and explain that location can enable automatic nearby results.

### Exercise 3: Camera rationale

Write a short rationale before requesting camera access for scanning a paper note.

**Solution:** `Allow camera access to scan a note you choose. You can also type the note instead.`

### Exercise 4: Revocation

The user grants microphone access, then revokes it in settings. What should the app do before recording next time?

**Solution:** Check the current permission status again and request access through the proper flow if the user starts recording. Handle denial without crashing.

## Coding challenge: Design a permission-aware feature

### Task

Design a profile-photo flow that supports a selected image, permission denial, and a fallback. Do not assume broad access is available.

### Solved answer

```text
User taps Add photo
Show choices: Select a photo or take a new photo
For Select a photo:
    launch the platform photo picker
    receive only the selected image access
    display preview
For Take a new photo:
    explain camera purpose in context
    check camera permission
    if granted: open capture flow
    else: keep picker and initials fallback available
When app returns to foreground:
    verify any needed access is still valid
```

This design separates the picker path from camera use, requests camera access only for capture, and preserves a usable profile without an image.

## Chapter recap

- Request only access that supports a real user feature.
- Ask in context and explain the benefit clearly.
- Handle denial, limited access, and revocation gracefully.
- Prefer narrow user-selected access when it meets the need.
- Access does not imply permission to retain or share data without limits.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
