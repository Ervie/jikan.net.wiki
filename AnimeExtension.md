## `AnimeExtension`

Enumeration with possible extensions for anime request.
```csharp
public enum JikanDotNet.AnimeExtension
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | Basic extension, no extra data. | 
| `1` | Episodes | Episodes extension, return data from "episodes" tab. | 
| `2` | CharactersStaff | Characters and staff extension, return list of basic information about characters appearing in the anime. | 
| `3` | Pictures | Pictures extension, return extra images of anime. | 
| `4` | Videos | Pictures extension, return information of videos related to anime. | 
| `5` | Stats | Statistics extension, return exact information about status and scores of anime among users. | 
| `6` | News | News extension, return basic information about all news related to anime. | 
| `7` | Forum | Forum extension, return basic information about all forum topics related to anime. | 
| `8` | MoreInfo | More info extension, return extra information stored in "more info" tab of anime. | 
| `9` | Recommendations | Recommendations extension, return extra information stored in "recommendation" tab of anime. | 
| `10` | Reviews | Reviews extension, return extra information stored in "reviews" tab of anime. | 
| `11` | UserUpdates | User Updates extension, return extra information about user updates stored in "stats" tab of anime. |