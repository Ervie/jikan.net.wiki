## GetAnimeRecommendations

Returns collection of anime recommendation. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/{title}/userrecs``

### Parameters

#### GetAnimeRecommendations(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for "Cowboy Bebop" recommendations.
Recommendations bebopRecommedations = await jikan.GetAnimeRecommendations(1);

// Print title of each recommended anime
foreach (var recommendation in bebopRecommedations.RecommendationCollection)
{
	Console.WriteLine(recommendation.Title);
}
```

## Recommendations Object Properties

`GetAnimeRecommendations` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Recommendations">Recommendations</a> object, which contains collection of `Recommendation` object. Schema of the latter:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Recommended anime/manga image URL. | 
| `String` | Title| Title of recommended anime/manga.. | 
| `Int64` | MalId | Mal Id of recommended anime/manga. | 
| `Nullable<Int32>` | RecommendationCount | Number of recommendations. | 
| `String` | RecommendationUrl | Url to recommendation. | 
| `String` | Url | Url to page of recommended anime/manga. | 
