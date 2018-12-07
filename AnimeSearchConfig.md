## `AnimeSearchConfig`

Model class of search configuration for advanced anime search.
```csharp
public class JikanDotNet.AnimeSearchConfig
    : ISearchConfig

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTime>` | EndDate | Filter end date of results. | 
| `Boolean` | GenreIncluded | If true, search anime of genres included in <see cref="P:JikanDotNet.AnimeSearchConfig.Genres">Genres</see>. If false, exlude genres included from <see cref="P:JikanDotNet.AnimeSearchConfig.Genres">Genres</see> from search result. /&gt; | 
| `ICollection<GenreSearch>` | Genres | Genres to seach/exclude. | 
| `AgeRating` | Rating | Age rating. | 
| `Nullable<Int32>` | Score | Minimum score results (1-10). | 
| `Nullable<DateTime>` | StartDate | Filter start date of results. | 
| `AiringStatus` | Status | Current status. | 
| `AnimeType` | Type | Anime type of searched result; | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ConfigToString() | Create query from current parameters for search request. | 