## GetAnimeRecommendationsAsync

Returns collection of anime recommendation. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/{title}/userrecs``

### Parameters

#### GetAnimeRecommendationsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for "Cowboy Bebop" recommendations.
var bebopRecommedations = await jikan.GetAnimeRecommendationsAsync(1);

// Print title of each recommended anime
foreach (var recommendation in bebopRecommedations.Data)
{
	Console.WriteLine(recommendation.Entry.Title);
}
```

## Recommendations Object Properties

`GetAnimeRecommendationsAsync` request return a collection <a href="https://github.com/Ervie/jikan.net/wiki/Recommendation">Recommendation</a> objects.