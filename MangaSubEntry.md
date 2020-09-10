## `MangaSubEntry`

Entry on manga model class (used in genres and magazines).
```csharp
public class JikanDotNet.MangaSubEntry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<MALSubItem>` | Authors | Manga's authors numerically indexed with array values. | 
| `ICollection<MALSubItem>` | Genres | Manga's genres numerically indexed with array values. | 
| `String` | ImageURL | Manga's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `Nullable<Int32>` | Members | Manga members count on MyAnimeList. | 
| `ICollection<String>` | Serializations | Manga's serialzations numerically indexed with array values. | 
| `String` | Synopsis | Manga's synopsis. | 
| `String` | Title | Title of the manga. | 
| `String` | Type | Manga type (e. g. "TV", "Movie"). | 
| `String` | Url | URL to manga page. | 
| `Nullable<Int32>` | Volumes | Manga's volume count. | 