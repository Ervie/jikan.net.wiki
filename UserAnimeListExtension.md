## `UserAnimeListExtension`

Enumeration with possible extensions for User anime list request.
```csharp
public enum JikanDotNet.UserAnimeListExtension
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All | Basic extension, parse data for all entries. | 
| `1` | Watching | Watching extension, parses only anime with watching status. | 
| `2` | Completed | Completed extension, parses only anime with completed status. | 
| `3` | OnHold | On hold extension, parses only anime with on hold status. | 
| `4` | Dropped | Dropped extension, parses only anime with dropped status. | 
| `5` | PlanToWatch | Plan to watch extension, parses only anime with plan to watch status. | 