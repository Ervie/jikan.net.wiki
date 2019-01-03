## `MangaExtension`

Enumeration with possible extensions for manga request.
```csharp
public enum JikanDotNet.MangaExtension
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | Basic extension, no extra data. | 
| `1` | Characters | Characters extension, return list of basic information about characters apeearing in the manga. | 
| `2` | Pictures | Pictures extension, return extra images of manga. | 
| `3` | Stats | Statistics extension, return exact information about status and scores of manga among users. | 
| `4` | News | News extension, return basic information about all news related to manga. | 
| `5` | Forum | Forum extension, return basic information about all forum topics related to manga. | 
| `6` | MoreInfo | More info extension, return extra information stored in "more info" tab of manga. | 
| `7` | Recommendations | Recommendations extension, return extra information stored in "recommendation" tab of manga. | 
| `8` | Reviews | Reviews extension, return extra information stored in "reviews" tab of anime. | 
| `9` | UserUpdates | User Updates extension, return extra information about user updates stored in "stats" tab of anime. | 

