This is a collection of three packages, containing extended assertion logic for unit tests.

- [SchauerLib.Assertions.Xunit](#schauerlibassertionsxunit): Delivers assertion extensions for XUnit 3
- [SchauerLib.Assertions.MsTest](#schauerlibassertionsmstest): Delivers assertion extensions for MsTest
- [SchauerLib.Assertions.Core](#schauerlibassertionscore): Required by the packages above. Shared logic.

The extensions itself are documented under [Extensions](#extensions); the invocation in context of the specific framework is documented under [XUnit](#assertionsxunit) and [MsTest](#assertionsmstest).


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


## SchauerLib.Assertions.Xunit

This package contains some XUnit 3 extensions. They are invoked by `Assert.<extension>;`. Example, given a class `PrimeNumbers`:

```
var p = PrimeNumbers.Next();
Assert
  .If(() => Assert.Equal(0, p % 2))
  .Then(() => Assert.Equal(2, p))
  .Else(() => Assert.NotEqual(1, p));
```

## SchauerLib.Assertions.MsTest

This package contains some MsTest extensions. They are invoked by `Assert.That.<extension>;`. Example:

```
var p = PrimeNumbers.Next();
Assert.That
  .If(() => Assert.Equal(0, p % 2))
  .Then(() => Assert.Equal(2, p))
  .Else(() => Assert.NotEqual(1, p));
```

## SchauerLib.Assertions.Core

This package contains the shared logic of the packages above.

### CombinedAssertionsRunner (class)

Static class, containing 
- a method `(bool Success, Exception? exception) RunAction(Action action)` to run an action and return success (passed/failed) and the exception in the latter case;
- a method `void RunAssertions(IEnumerable<Action> actions, int? minMatches, int? maxMatches)` running the actions from the list, counting matches, and throwing an exception if the number of passed actions are not between `minMatches` and `maxMatches`, if not `null`. 

  There is an overload `void RunAssertions(int? min, int? max, Action firstAssert, Action secondAssert, params Action[] moreAsserts)` as well.

### IfThenCollector, IfThenElseCollector (classes)

Calling `Assert.[If|IfPass|IfFail](...)` returns an `IfThenCollector` containing 
- the `Action ifAction`, 
- a parameter `bool checkThenOnPass` describing whether this is the result of `IfPass` or `IfFail`,
- and a method `IfThenElseCollector Then(Action thenAction)`.

The returned `IfThenElseCollector` has a method `Else(Action elseAction)`.

During runtime `ifAction` is invoked, and depending on whether this throws an exception and the value of `checkThenOnPass` either `thenAction` or `elseAction` is invoked.