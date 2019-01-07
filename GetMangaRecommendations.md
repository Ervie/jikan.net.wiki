## GetMangaRecommendations

Returns collection of manga recommendation. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/{title}/userrecs``

### Parameters

#### GetMangaRecommendations(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for "Berserk"  manga recommendations.
Recommendations berserkRecommendations = await jikan.GetMangaRecommendations(2);

// Print title of each recommended manga
foreach (var recommendation in berserkRecommendations.RecommendationCollection)
{
	Console.WriteLine(recommendation.Title);
}
```

## Recommendations Object Properties

`GetMangaRecommendations` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Recommendations">Recommendations</a> object, which contains collection of `Recommendation` object. Schema of the latter:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Recommended anime/manga image URL. | 
| `String` | Title| Title of recommended anime/manga.. | 
| `Int64` | MalId | Mal Id of recommended anime/manga. | 
| `Nullable<Int32>` | RecommendationCount | Number of recommendations. | 
| `String` | RecommendationUrl | Url to recommendation. | 
| `String` | Url | Url to page of recommended anime/manga. | 
