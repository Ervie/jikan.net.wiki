## `AiringStatus`

Current status of anime or manga (search config).
```csharp
public enum JikanDotNet.Status
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | EveryStatus | Allow all statuses to be displayed in results. | 
| `1` | Airing | Airing (anime) or publishing (manga) status. | 
| `2` | Completed | Completed status. | 
| `3` | Upcoming | Upcoming status. | 