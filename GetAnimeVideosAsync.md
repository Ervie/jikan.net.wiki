## GetAnimeVideosAsync

Returns collections of videos related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/video``

### Parameters

#### GetAnimeVideosAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for episodes of "Cowboy Bebop" videos
var videos = await jikan.GetAnimeVideosAsync(1);

// Print each episode video title
foreach (var episode in videos.Data.EpisodeVideos)
{
	Console.WriteLine("Episode " + episode.NumberedTitle + ": " + episode.Title);
}

// Print each promo video title
foreach (var promo in videos.Data.PromoVideos)
{
	Console.WriteLine(promo.Title);
}
```

## AnimeVideos Object Properties

`GetAnimeVideosAsync` request returns an object of <a href="https://github.com/Ervie/jikan.net/wiki/AnimeVideos">AnimeVideos</a> type.