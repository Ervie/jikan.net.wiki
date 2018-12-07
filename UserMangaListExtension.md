## `UserMangaListExtension`

Enumeration with possible extensions for User manga list request.
```csharp
public enum JikanDotNet.UserMangaListExtension
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All | Basic extension, parse data for all entries. | 
| `1` | Reading | Reading extension, parses only manga with reading status. | 
| `2` | Completed | Completed extension, parses only manga with completed status. | 
| `3` | OnHold | On hold extension, parses only manga with on hold status. | 
| `4` | Dropped | Dropped extension, parses only manga with dropped status. | 
| `5` | PlanToRead | Plan to read extension, parses only manga with plan to read status. | 
