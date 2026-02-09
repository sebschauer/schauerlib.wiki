This is a collection of three packages, containing extended assertion logic for unit tests.

- [Assertions.Xunit](#assertionsxunit): Delivers assertion extensions for XUnit 3
- [Assertions.MsTest](#assertionsmstest): Delivers assertion extensions for MsTest
- Assertions.Core: Required by the packages above. Shared logic.

The extensions itself are documented under [Extensions](#extensions); the invocation in context of the specific framework is documented under [XUnit](#assertionsxunit) and [MsTest](#assertionsmstest).

## Assertions.Xunit

This package contains some XUnit 3 extensions. They are invoked by `Assert.<extension>;`. Example, given a class `PrimeNumbers`:

```
var p = PrimeNumbers.Next();
Assert
  .If(() => Assert.Equal(0, p % 2))
  .Then(() => Assert.Equal(2, p))
  .Else(() => Assert.NotEqual(1, p));
```

## Assertions.MsTest

This package contains some MsTest extensions. They are invoked by `Assert.That.<extension>;`. Example:

```
var p = PrimeNumbers.Next();
Assert.That
  .If(() => Assert.Equal(0, p % 2))
  .Then(() => Assert.Equal(2, p))
  .Else(() => Assert.NotEqual(1, p));
```

## Extensions

The following extensions are available. Usually they need a number of `Action` objects which contain the basic assertions to run. They are interpreted as having passed in case of throwing no error, otherwise it's interpreted as failed test.

### EitherOr, Xor

`static void EitherOr(this Assert _, Action firstAssert, Action secondAssert, params Action[] moreAsserts)`

Passes the test if exactly one of the given assertions is passing and all others are failing. 

`Xor` is an alias of this with the same signature.

### NeitherNor

`static void NeitherNor(this Assert _, Action firstAssert, Action secondAssert, params Action[] moreAsserts)`

Passes the test if all assertions passed by the caller are failing.

### Or

`static void Or(this Assert _, Action firstAssert, Action secondAssert, params Action[] moreAsserts)`

Passes the test if at least one of the assertions passed by the caller is passing.

### PassesExactly

`static void PassesExactly(this Assert _, int? minPasses, int? maxPasses, params Action[] asserts)`

Passes if minPasses <= number of passing assertions <= maxPasses. If minPasses or maxPasses is null, the comparison is not executed.

### If, IfPass

`static IfThenCollector IfPass(this Assert _, Action ifAction)`

Allows to implement conditional testing:

```
var p = PrimeNumbers.Next();
Assert
  .IfPass(() => Assert.Equal(0, p % 2))
  .Then(() => Assert.Equal(2, p))
  .Else(() => Assert.NotEqual(1, p));
```

`Else` is optional. `If` is an alias of `IfPass`. If the `If` assertion passes, then the `Then` assertion is tested, otherwise the `Else` assertion, if available.

### IfFail

Allows to implement negative conditional testing:

```
var p = PrimeNumbers.Next();
Assert
  .IfFail(() => Assert.Equal(1, p % 2))
  .Then(() => Assert.Equal(2, p))
  .Else(() => Assert.NotEqual(1, p));
```

`Else` is optional. If the `IfFail` assertion fails, then the `Then` assertion is tested, otherwise the `Else` assertion, if available.