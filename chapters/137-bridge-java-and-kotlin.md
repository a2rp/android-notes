# Chapter 137 - Bridge Java and Kotlin

Android projects often combine Kotlin and Java. Both languages can call each other's code, but nullability, properties, generics, and generated method signatures need attention. Clear boundaries make mixed-language projects safer and easier to maintain.

## Call Java from Kotlin

Kotlin can call Java methods and fields directly. Java types without nullability annotations become platform types, written by Kotlin as `Type!`. Kotlin cannot know whether a platform value may be null, so validate it or improve the Java annotations instead of assuming it is safe.

```java
public final class JavaProfile {
    private final String displayName;

    public JavaProfile(String displayName) {
        this.displayName = displayName;
    }

    public String getDisplayName() {
        return displayName;
    }
}
```

Kotlin reads a Java getter as a property:

```kotlin
fun greeting(profile: JavaProfile): String {
    val name = profile.displayName?.takeIf { it.isNotBlank() } ?: "there"
    return "Hello, $name"
}
```

If the Java method is guaranteed non-null, add suitable nullability annotations recognized by the project. If it may be null, model that clearly and handle it at the boundary.

## Call Kotlin from Java

Kotlin top-level functions compile to static methods on a generated file class. `@file:JvmName` can give that Java-facing class a stable name. Companion object functions are not always Java static methods unless annotated or accessed through the companion instance.

```kotlin
@file:JvmName("TextFormatters")

package com.example.shared

fun formatLabel(value: String): String = value.trim().uppercase()
```

Java can call the generated method as `TextFormatters.formatLabel(" lesson ")`. Confirm the package and generated class name from the Kotlin file and annotations.

## Design Java-friendly APIs

- Use `@JvmStatic` when Java callers need a static method from an object or companion.
- Use `@JvmOverloads` selectively when Java callers need overloads for default parameters.
- Use `@JvmName` to avoid JVM signature clashes or give a generated method a clear Java name.
- Consider `@JvmField` only when a public field is intentionally part of the API.
- Prefer explicit nullability annotations on Java APIs used by Kotlin.

Avoid adding annotations just to make Java syntax shorter. Public JVM signatures are part of the API and should remain stable and understandable.

## Handle generics and collections

Java generics can have weaker nullability guarantees than Kotlin generics. Collections passed across the boundary may be mutable even when Kotlin code holds them in a read-only `List` interface. Do not assume a Java caller cannot mutate shared data. Copy collections when ownership or immutability matters.

## Handle exceptions and coroutines

Java checked exceptions are not enforced by Kotlin callers, though runtime failures can still occur. Kotlin functions called from Java may need `@Throws` when Java callers depend on a declared exception contract.

Java cannot directly call a suspending Kotlin function as a normal synchronous method. Provide a callback, `CompletableFuture`, or a clearly scoped coroutine bridge for Java callers. Avoid blocking the main thread with `runBlocking` to bridge an asynchronous API.

## Questions with answers

1. **What is a platform type?** A Java type whose nullability Kotlin cannot determine from available annotations.
2. **How does Kotlin usually access a Java getter?** As a property, such as `profile.displayName`.
3. **What can `@JvmOverloads` do?** Generate Java overloads for selected Kotlin functions that use default parameter values.
4. **Can Java call a Kotlin suspend function like an ordinary synchronous method?** No. Use an asynchronous bridge appropriate to the Java API.
5. **Why can a Kotlin read-only list still be risky across Java interop?** A Java reference may mutate the underlying collection if it has access to a mutable object.

## Solved exercises

1. **Kotlin crashes when a Java getter returns null.** Add or consume nullability annotations and handle the nullable result at the boundary.
2. **Java cannot find a top-level Kotlin utility under the expected class name.** Check the generated file class or assign an explicit `@file:JvmName`.
3. **A Java caller mutates a list that Kotlin assumed would never change.** Copy the collection at the ownership boundary or expose an immutable abstraction with controlled access.
4. **A Java method blocks while waiting for a Kotlin coroutine.** Change the API to callback, future, or another asynchronous contract instead of blocking the UI thread.

## Solved coding challenge: safely normalize a Java string

Given a Java method that may return null, convert the result to a non-empty Kotlin label.

```kotlin
fun safeLabel(javaValue: String?): String =
    javaValue?.trim()?.takeIf { it.isNotEmpty() } ?: "Untitled"
```

For `"  Notes  "`, the result is `"Notes"`. For null or a blank string, it returns `"Untitled"`. Prefer nullability annotations so Kotlin callers can see the real contract at compile time.

## Chapter recap

Java and Kotlin interoperate directly, but platform nullability, generated JVM signatures, mutable collections, and asynchronous APIs need deliberate design. Annotate contracts, keep Java-facing APIs clear, and avoid blocking bridges for coroutines.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
