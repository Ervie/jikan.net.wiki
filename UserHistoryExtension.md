## `UserHistoryExtension`

Enumeration with possible extensions for User history request.
```csharp
public enum JikanDotNet.UserHistoryExtension
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Both | Basic extension, parse data for both anime and manga history. | 
| `1` | Anime | Anime extension, parses only history about anime. | 
| `2` | Manga | Manga extension, parses only history about manga. | 