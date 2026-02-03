Namespace: `SchauerLib.Types.Option`

Classes:
```
Option<T>
   |
   +-- Some<T>
   |
   +-- None<T>
```

## `Option<T>`

Represents a structure which MAYBE contains an object of type `T`. 

### Properties

`IsSome`: `true` if the `Option<T>` object is a `Some<T>` object, otherwise `false`.

`IsNone`: `true` if the `Option<T>` object is a `None<T>` object, otherwise `false`.

### Extension methods

#### ToOptionSome 

`Some<T> ToOptionSome(this T value)`

Wraps `value` into a `Some<T>` object.

#### ToOptionNone 

`None<T> ToOptionNone(this T value)`

Returns the `None<T>` object.

#### Bind

Applies a function to the result's data if result is `Some`.

- `Option<TOut> Bind<TIn, TOut>(this Option<TIn> option, Func<TIn, Option<TOut>> function)`
  
  Returns `function(option)` if `option` is `Some<TIn>`, otherwise returns `None<TOut>`.

- `Option<TOut> Bind<TIn, TState, TOut>(this Option<TIn> option, Func<TIn, TState, Option<TOut>> function, TState state)`
  
  Returns `function(option, state)` if `option` is `Some<TIn>`, otherwise returns `None<TOut>`.

- `TOut Reduce<TIn, TOut>(this Option<TIn> option, Func<TIn, TOut> someReducer, TOut noneValue)`
  
  Returns `someReducer(option)` if `option` is `Some<TIn>`, otherwise returns `noneValue`.


## `Some<T>`

Represents a data type holding a value of type `T`.

### Properties

#### `T Value`
The encapsulated data.

## `Some`

Static class for creating a `Some<T>` object by calling ```Some<int> some = Some.Of(5);```.

### Methods

#### `static Some<T> Of<T>(T value)`
Returns a new `Some<T>` object encapsulating `value`.


## `None<T>`

A singleton class: Per type `T` only one `None<T>` exists (_the_ `None<int>`).

## `None`

Static class for getting the `None<T>` object by calling ```None<int> none = None.Of<int>();```.

### Methods

#### `static None<T> Of<T>()`
Returns the `None<T>` object instance.
