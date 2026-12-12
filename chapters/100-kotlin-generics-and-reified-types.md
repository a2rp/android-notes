# Chapter 100 - Use Kotlin Generics and Reified Types

Generics let classes and functions work with different types while preserving compile-time type safety. Instead of storing everything as `Any`, a generic API remembers the type it accepts and returns.

## A generic class

```kotlin
class Box<T>(var value: T)

val nameBox = Box("Android")
val countBox = Box(3)
```

`T` is a type parameter. Kotlin infers `String` for `nameBox` and `Int` for `countBox`, so reading `nameBox.value` has type `String` without a cast.

## Generic functions

```kotlin
fun <T> firstOrNull(items: List<T>): T? = items.firstOrNull()

val firstName: String? = firstOrNull(listOf("Asha", "Ravi"))
val firstNumber: Int? = firstOrNull(listOf(4, 8, 12))
```

The function's `T` connects its input and output. Type inference chooses the appropriate type at the call site.

## Multiple type parameters

```kotlin
data class PairOf<A, B>(val first: A, val second: B)

val result = PairOf("score", 95)
```

`A` and `B` can represent different types. Use meaningful names for public APIs when they improve readability, such as `Key` and `Value`.

## Upper bounds

A bound restricts which types are accepted. For example, `Comparable<T>` allows values that can be compared with each other:

```kotlin
fun <T : Comparable<T>> larger(first: T, second: T): T =
    if (first >= second) first else second

val highest = larger(7, 12)
val laterName = larger("Mira", "Asha")
```

Both `Int` and `String` support comparison with their own type. A type that does not meet the bound cannot be passed.

## Variance: producer and consumer

Variance describes how generic types relate when their type arguments have a subtype relationship.

- `out T` means the type produces values of `T`. It can safely be read as a broader parent type.
- `in T` means the type consumes values of `T`. It can safely accept a narrower child type in a broader consumer slot.
- No annotation means the type may both read and write `T`, so Kotlin keeps it invariant.

```kotlin
interface Source<out T> {
    fun next(): T
}

interface Sink<in T> {
    fun accept(value: T)
}
```

A `Source<String>` can be used where a `Source<CharSequence>` is expected because it only returns strings. A `Sink<CharSequence>` can be used where a `Sink<String>` is expected because it can accept every string.

## Generic Android repository

```kotlin
interface DataSource<T> {
    suspend fun load(): T
}

class ScreenLoader<T>(private val source: DataSource<T>) {
    suspend fun refresh(): T = source.load()
}
```

This abstraction can load many model types. Keep generic APIs only when there is genuinely shared behavior; a generic type can make a simple feature harder to understand if overused.

## Type erasure and reified parameters

On the JVM, generic type arguments are usually erased at runtime. A normal generic function cannot check `value is T` because `T` is not available at runtime. An `inline` function with a `reified` type parameter can use the actual type at the call site:

```kotlin
inline fun <reified T> Any?.isType(): Boolean = this is T

val isText = "hello".isType<String>()
val isNumber = "hello".isType<Int>()
```

`reified` works only with inline functions. Avoid using it as a substitute for explicit design where a type value or sealed model would be clearer.

## Questions with answers

1. **Why use `Box<T>` instead of `Box<Any>`?** A generic box retains its value's type and avoids unsafe casts.
2. **What does an upper bound do?** It restricts a type argument to types that satisfy a required capability or parent type.
3. **What does `out T` mean?** The API produces `T` values and does not consume them in unsafe positions.
4. **Why does a normal generic function not know `T` at runtime?** Generic type information is erased on the JVM in typical execution.
5. **What enables `reified T`?** An inline function, which makes the type information available at its call site.

## Solved exercises

1. **Write a generic function that returns the last item or null.**

   ```kotlin
   fun <T> lastOrNull(items: List<T>): T? = items.lastOrNull()
   ```

2. **Restrict a function to numeric values.**

   ```kotlin
   fun <T : Number> asDouble(value: T): Double = value.toDouble()
   ```

3. **A type is only returned from an interface. Which variance can it use?** `out T`.
4. **A type is only accepted as an argument. Which variance can it use?** `in T`.
5. **Why does `value is T` fail in an ordinary generic function?** The type argument is erased at runtime. Use an inline reified function or pass a `Class`/`KClass` token when appropriate.

## Solved coding challenge: generic result wrapper

```kotlin
sealed interface LoadState<out T> {
    data object Loading : LoadState<Nothing>
    data class Success<T>(val data: T) : LoadState<T>
    data class Failure(val message: String) : LoadState<Nothing>
}

fun <T> LoadState<T>.valueOrNull(): T? =
    when (this) {
        is LoadState.Success -> data
        is LoadState.Loading -> null
        is LoadState.Failure -> null
    }
```

`LoadState` is covariant because it only returns `T`. `Loading` and `Failure` use `Nothing`, which can safely stand in for any output type. A screen can pattern-match on the states and display the right content.

## Chapter recap

Generics connect input and output types safely. Bounds require capabilities, variance describes producer and consumer positions, and reified type parameters allow limited runtime type checks inside inline functions.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
