## GetMangaRecommendationsAsync

Returns collection of manga recommendation. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/{title}/userrecs``

### Parameters

#### GetMangaRecommendationsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 


### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan();

// Send request for "Berserk"  manga recommendations.
var berserkRecommendations = await jikan.GetMangaRecommendationsAsync(2);

// Print title of each recommended manga
foreach (var recommendation in berserkRecommendations.Data)
{
	Console.WriteLine(recommendation.Entry.Title);
}
```

## Recommendations Object Properties

`GetMangaRecommendationsAsync` request return a collection <a href="https://github.com/Ervie/jikan.net/wiki/Recommendation">Recommendation</a> objects.
