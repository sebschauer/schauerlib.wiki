Namespace: `SchauerLib.Types.Result`

Classes:
```
Result<TSucc, TFail>
   |
   +-- Success<TSucc, TFail>
   |
   +-- Failure<TSucc, TFail>
```

## `Result<TSucc, TFail>`

Represents a structure which contains an object of EITHER type `TSucc` OR `TFail`, enabling railway oriented programming in C#. 

There are some static classes included which set `TFail` to `Exception` due to this purpose and for better reading in that case.

### Properties

#### `bool IsSuccess`
`true` if the `Result<TSucc, TFail>` object is a `Success<TSucc, TFail>` object, otherwise `false`.

#### `bool IsFailure`
`true` if the `Result<TSucc, TFail>` object is a `Failure<TSucc, TFail>` object, otherwise `false`.

### `object? Content`
The content of the child object, either `TSucc Value` or `TFail FailData`.

### Extension methods

#### `Result<TSuccOut, TFail> Bind<TSuccIn, TSuccOut, TFail>(this Result<TSuccIn, TFail> result, Func<TSuccIn, Result<TSuccOut, TFail>> succesTransformer)`
Returns `successTransformer(result.Value)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, TFail>`.

#### `Result<TSuccOut, TFail> Bind<TSuccIn, TSuccOut, TFail, TState>(this Result<TSuccIn, TFail> result, Func<TSuccIn, TState, Result<TSuccOut, TFail>> succesTransformer, TState state)`
Returns `successTransformer(result.Value, state)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, TFail>`.

#### `Result<TSuccOut, TFailOut> Bind<TSuccIn, TFailIn, TSuccOut, TFailOut>(this Result<TSuccIn, TFailIn> result, Func<TSuccIn, Result<TSuccOut, TFailOut>> succesTransformer, Func<TFailIn, Result<TSuccOut, TFailOut>> failureTransformer)`
Returns `successTransformer(result.Value)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `failureTransformer(result.FailData)` will be returned.

#### `Result<TSuccOut, TFailOut> Bind<TSuccIn, TFailIn, TSuccOut, TFailOut, TState>(this Result<TSuccIn, TFailIn> result, Func<TSuccIn, TState, Result<TSuccOut, TFailOut>> succesTransformer, Func<TFailIn, Result<TSuccOut, TFailOut>> failureTransformer, TState state)`
Returns `successTransformer(result.Value, state)` if `result` is of `Success<TSucc, TFail>` type. Otherwise `failureTransformer(result.FailData)` will be returned.

#### `TOut Reduce<TSucc, TFail, TOut>(this Result<TSucc, TFail> result, Func<TSucc, TOut> successReducer, Func<TFail, TOut> failureReducer)`
Returns `successReducer(result.Value)` if `result` is of `Success<TSucc, TFail>` type, otherwise `failureReducer(result.FailData)`.

#### `TOut Reduce<TSucc, TFail, TOut, TState>(this Result<TSucc, TFail> result, Func<TSucc, TState, TOut> successReducer, Func<TFail, TOut> failureReducer, TState state)`
Returns `successReducer(result.Value, state)` if `result` is of `Success<TSucc, TFail>` type, otherwise `failureReducer(result.FailData)`.

#### `Result<TSuccOut, Exception> Bind<TSuccIn, TSuccOut>(this Result<TSuccIn, Exception> result, Func<TSuccIn, Result<TSuccOut, Exception>> successTransformer)`
Returns `successTransformer(result.Value)` if `result` is of `Success<TSuccIn, Exception>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, Exception>`.

#### `Result<TSuccOut, Exception> Bind<TSuccIn, TSuccOut, TState>(this Result<TSuccIn, Exception> result, Func<TSuccIn, TState, Result<TSuccOut, Exception>> successTransformer, TState state)`
Returns `successTransformer(result.Value, state)` if `result` is of `Success<TSuccIn, Exception>` type. Otherwise `result.FailData` will be returned, enveloped in the new Type `Failure<TSuccOut, Exception>`.