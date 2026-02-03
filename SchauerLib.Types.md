This nuget contains implementations of some very useful types known from functional programming for C#:

- [Option](SchauerLib.Types.Option-T): An `Option<T>: Some<T> | None` type, in some languages also known as Maybe, together with a Bind() and Reduce().
- [Result](SchauerLib.Types.Result-TSucc,-TFail): A `Result<TSucc, TFail>: Success<TSucc> | Failure<TFail>` type, in some languages known as Either, together with some Bind() and a Reduce() method.

