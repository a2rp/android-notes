# Chapter 077 - Write Unit Tests for Kotlin Logic

A unit test checks a small piece of logic in isolation. It helps catch mistakes quickly and documents expected behavior. Good unit tests are deterministic, fast, and focused on observable results.

## Arrange, Act, Assert

1. **Arrange:** prepare inputs and dependencies.
2. **Act:** call the function being tested.
3. **Assert:** compare actual behavior with the expected result.

```kotlin
class PriceCalculator {
    fun total(price: Int, quantity: Int): Int {
        require(price >= 0 && quantity >= 0)
        return price * quantity
    }
}

class PriceCalculatorTest {
    private val calculator = PriceCalculator()

    @Test
    fun totalMultipliesPriceAndQuantity() {
        val actual = calculator.total(price = 40, quantity = 3)
        assertEquals(120, actual)
    }
}
```

Keep each test name descriptive. This test says what behavior is expected, not how the method is implemented.

## Test boundaries and invalid inputs

```kotlin
@Test
fun totalRejectsNegativePrice() {
    assertThrows<IllegalArgumentException> {
        PriceCalculator().total(price = -1, quantity = 2)
    }
}
```

Test normal values, edge cases, and invalid values. Avoid testing every trivial property getter; prioritize logic where a bug could affect behavior.

## Keep tests isolated

A unit test should not depend on real network access, current time, random values, or shared mutable state. Inject collaborators so a test can substitute deterministic fakes.

```kotlin
interface Clock { fun nowMillis(): Long }

class Greeting(private val clock: Clock) {
    fun message(): String = if (clock.nowMillis() < 12) "Good morning" else "Hello"
}
```

A fake clock lets the test choose the time without waiting or reading the real device clock.

## Test names and structure

Use one behavior per test. Clear setup methods are fine, but avoid hidden global setup that makes failures hard to trace. When several inputs test the same rule, parameterized tests can reduce repetition.

## Questions with answers

1. **What does a unit test verify?** A small unit of behavior in isolation.
2. **What are Arrange, Act, Assert?** Setup, perform the behavior, and verify the outcome.
3. **Should a unit test call a live API?** No. Use a fake or mock for deterministic tests.
4. **Why inject a clock?** Tests can control time and avoid flaky dependence on the real clock.
5. **Should one test verify many unrelated behaviors?** No. Focus it on one behavior so failures are clear.

## Solved exercises

1. **Test that a function adds 5 and 7.** Assert that the result is 12.
2. **A test occasionally fails depending on time of day.** Replace the real clock with an injected fake clock.
3. **A test sends requests to a server.** Replace the network collaborator with a deterministic fake in a unit test.
4. **Test empty input for a sum function.** Assert that it returns the defined identity value, commonly 0.

## Solved coding challenge: test a grade function

```kotlin
fun grade(score: Int): String {
    require(score in 0..100)
    return when {
        score >= 90 -> "A"
        score >= 80 -> "B"
        score >= 70 -> "C"
        else -> "Needs practice"
    }
}

class GradeTest {
    @Test fun ninetyIsA() = assertEquals("A", grade(90))
    @Test fun eightyNineIsB() = assertEquals("B", grade(89))
    @Test fun zeroNeedsPractice() = assertEquals("Needs practice", grade(0))
    @Test fun overOneHundredIsRejected() {
        assertThrows<IllegalArgumentException> { grade(101) }
    }
}
```

The tests check boundaries, a typical value, and invalid input. Boundary cases such as 79/80 and 89/90 are especially useful for branch logic.

## Chapter recap

Unit tests protect isolated logic. Use Arrange-Act-Assert, inject unstable dependencies, test boundary cases, and write descriptive tests that focus on one behavior.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
