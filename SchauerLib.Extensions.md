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

