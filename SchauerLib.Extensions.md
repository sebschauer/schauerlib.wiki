This NuGet contains various extension methods which I found useful to have over time.

Namespace: `SchauerLib.Extensions`

## String Extensions

### Without

`string? Without(this string? haystack, params string?[] needles)`

Replaces all occurences of all `needles` in `haystack` by the empty string. Preserves us to write code like
```
// too complex
var cleaned = rawString
  .Replace(".", "")
  .Replace(",", "")
  .Replace(" ", "");
```
Instead it's possible to write 
```
var cleaned = rawString.Without(".", ",", " ");
```
If `haystack is null`, then `null` is returned.

If a `needle is null`, then nothing is replaced for this `needle`.


## Collection Extensions

### FirstOf
`TElement? FirstOf<TElement>(this IEnumerable collection) where TElement : class`

Returns the first element of type `TElement` in `collection`, casted as `TElement`. If no element is found which fulfills the test `element is TElement`, then `null` is returned.

### Without
`IEnumerable<T> Without<T>(this IEnumerable<T> collection, params T[] removeItems)`

Returns a list not containing any of the elements of `removeItems`.


## Generic Extensions

### IsOneOf
`bool IsOneOf<T>(this T element, params  T[] candidates)`

Returns true if `element` is contained in `candidates`, otherwise false.