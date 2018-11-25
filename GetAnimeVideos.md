## GetAnimeVideos

Returns collections of videos related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/video``

### Parameters

#### GetAnimeVideos(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for episodes of "Cowboy Bebop" videos
AnimeVideos videos = jikan.GetAnimeVideos(1).Result;

// Print each episode video title
foreach (var episode in videos.EpisodeVideos)
{
	Console.WriteLine("Episode " + episode.NumberedTitle + ": " + episode.Title);
}

// Print each promo video title
foreach (var promo in videos.PromoVideos)
{
	Console.WriteLine(promo.Title);
}
```

## AnimeVideos Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<EpisodeVideo>` | EpisodeVideos | Anime's related episode videos URLs. | 
| `ICollection<PromoVideo>` | PromoVideos | Anime's related promo videos URLs. | 

To check sub classes schema, go to <a href=PromoVideo>PromoVideo</a> and <a href=EpisodeVideos >EpisodeVideos </a> pages.