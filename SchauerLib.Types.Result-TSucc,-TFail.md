Namespace: `SchauerLib.Types.Result`

Classes:
```
Result<TSucc, TFail>
   |
   +-- Success<TSucc, TFail>
   |      |
   |      +-- Success<TSucc> (TFail = Exception)
   |
   +-- Failure<TSucc, TFail>
          |
          +-- Failure<TSucc> (TFail = Exception)
```

## `Result<TSucc, TFail>`

Represents a structure which contains an object of EITHER type `TSucc` OR `TFail`, enabling railway oriented programming in C#. 

There are some static classes included which set `TFail` to `Exception` due to this purpose and for better reading in that case.

### Properties

#### `bool IsSuccess`
`true` if the `Result<TSucc, TFail>` object is a `Success<TSucc, TFail>` object, otherwise `false`.

#### `bool IsFailure`
`true` if the `Result<TSucc, TFail>` object is a `Failure<TSucc, TFail>` object, otherwise `false`.

#### `object? Content`
The content of the child object, either `TSucc Value` or `TFail FailData`.

### Extension methods

#### Bind (generic)

Applies a function to result's value if result is `Success`. Various overloads with state applied to the function as well as a function transforming the faildata.

- `Result<TSuccOut, TFail> Bind<TSuccIn, TSuccOut, TFail>(this Result<TSuccIn, TFail> result, Func<TSuccIn, Result<TSuccOut, TFail>> succesTransformer)`

  Returns `successTransformer(result.Value)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, TFail>`.

- `Result<TSuccOut, TFail> Bind<TSuccIn, TSuccOut, TFail, TState>(this Result<TSuccIn, TFail> result, Func<TSuccIn, TState, Result<TSuccOut, TFail>> succesTransformer, TState state)`

  Returns `successTransformer(result.Value, state)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, TFail>`.

- `Result<TSuccOut, TFailOut> Bind<TSuccIn, TFailIn, TSuccOut, TFailOut>(this Result<TSuccIn, TFailIn> result, Func<TSuccIn, Result<TSuccOut, TFailOut>> succesTransformer, Func<TFailIn, Result<TSuccOut, TFailOut>> failureTransformer)`

  Returns `successTransformer(result.Value)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `failureTransformer(result.FailData)` will be returned.

- `Result<TSuccOut, TFailOut> Bind<TSuccIn, TFailIn, TSuccOut, TFailOut, TState>(this Result<TSuccIn, TFailIn> result, Func<TSuccIn, TState, Result<TSuccOut, TFailOut>> succesTransformer, Func<TFailIn, Result<TSuccOut, TFailOut>> failureTransformer, TState state)`

  Returns `successTransformer(result.Value, state)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `failureTransformer(result.FailData)` will be returned.

#### Bind (Exception failure type)

- `Result<TSuccOut, Exception> Bind<TSuccIn, TSuccOut>(this Result<TSuccIn, Exception> result, Func<TSuccIn, Result<TSuccOut, Exception>> successTransformer)`

  Returns `successTransformer(result.Value)` if `result` is of `Success<TSuccIn, Exception>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, Exception>`.

- `Result<TSuccOut, Exception> Bind<TSuccIn, TSuccOut, TState>(this Result<TSuccIn, Exception> result, Func<TSuccIn, TState, Result<TSuccOut, Exception>> successTransformer, TState state)`

  Returns `successTransformer(result.Value, state)` if `result` is of `Success<TSuccIn, Exception>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, Exception>`.

#### Reduce

Transforms a result to a given type by functions for the success and the failure case.

- `TOut Reduce<TSucc, TFail, TOut>(this Result<TSucc, TFail> result, Func<TSucc, TOut> successReducer, Func<TFail, TOut> failureReducer)`

  Returns `successReducer(result.Value)` if `result` is of `Success<TSucc, TFail>` type, otherwise `failureReducer(result.FailData)`.

- `TOut Reduce<TSucc, TFail, TOut, TState>(this Result<TSucc, TFail> result, Func<TSucc, TState, TOut> successReducer, Func<TFail, TOut> failureReducer, TState state)`

  Returns `successReducer(result.Value, state)` if `result` is of `Success<TSucc, TFail>` type, otherwise `failureReducer(result.FailData)`.


## `Success<TSucc, TFail>`

The data structure representing success (with generic failure type).

### Properties

#### `TSucc Value`
The encapsulated data.

### Methods

#### `static Failure<TSucc, TFail> GetFailure<TFail>(TFail failData)`
Creates a failure object; useful for fluent notation: ```Result<int, MyError> err = Success<int>.GetFailure(new MyError());```

## `Success`

Static class for constructing success objects with failure type `Exception` fluently: ```Success<int> success = Success.Of(5);```

### Methods

#### `static Success<TSucc> Of<TSucc>(TSucc value)`
Wraps `value` into a `Success<TSucc, Exception>` object.


## `Failure<TSucc, TFail>`

Represents a failure with wrapped faildata.

### Properties

#### `TFail FailData`
The content of the failure.

## `Failure`

Static class for creating objects with non-generic failure type `Exception` fluently: ```Result<int, Exception> failure = Failure.Of<int>(new OutOfBoundsException());```