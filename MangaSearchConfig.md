## `MangaSearchConfig`

Model class of search configuration for advanced manga search.
```csharp
public class JikanDotNet.MangaSearchConfig
    : ISearchConfig

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTime>` | EndDate | Filter end date of results. | 
| `Boolean` | GenreIncluded | If true, search manga of genres included in <see cref="P:JikanDotNet.MangaSearchConfig.Genres">Genres</see>. If false, exlude genres included from <see cref="P:JikanDotNet.MangaSearchConfig.Genres">Genres</see> from search result. /&gt; | 
| `ICollection<GenreSearch>` | Genres | Genres to seach/exclude. | 
| `AgeRating` | Rating | Age rating. | 
| `Nullable<Int32>` | Score | Minimum score results (1-10). | 
| `Nullable<DateTime>` | StartDate | Filter start date of results. | 
| `Status` | Status | Current status. | 
| `MangaType` | Type | Manga type of searched result; | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ConfigToString() | Create query from current parameters for search request. | 

