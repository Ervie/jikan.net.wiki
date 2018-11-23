## `UserExtension`

Enumeration with possible extensions for user request.
```csharp
public enum JikanDotNet.UserExtension
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Profile | Basic extension, profile data. | 
| `1` | History | History extension, return data about user's history. | 
| `2` | Friends | History extension, return data about user's friends. | 
| `3` | AnimeList | History extension, return data about user's anime list. | 
| `4` | MangaList | History extension, return data about user's manga list. | 