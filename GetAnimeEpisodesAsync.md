## GetAnimeEpisodesAsync

Return collection of episodes from anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/episodes``

### Parameters

#### GetAnimeEpisodesAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

#### GetAnimeEpisodesAsync(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 
| `Int32` | page | Number of the page. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();
// Send request for episodes of "Cowboy Bebop" anime
var episodes = await jikan.GetAnimeEpisodesAsync(1);

// Output -> "1"
Console.WriteLine("Last page: " + episodes.Pagination.LastVisiblePage);

// Print number and English title of each episode
foreach (AnimeEpisode episode in episodes.Data)
{
	Console.WriteLine("Episode " + episode.MalId + ", English title: " + episode.Title);
}
```

Some anime have too much episodes to send smoothly over one request. Episodes are splitted into a pages with page size of 100.

```csharp
// Send request for episodes of "One Piece" anime -> loads data of episodes from 1 to 100
var onePieceEpisodes = await jikan.GetAnimeEpisodesAsync(21);

// Send request for episodes of "One Piece" anime -> loads data of episodes from 1 to 100
onePieceEpisodes = await jikan.GetAnimeEpisodesAsync(21,1);

// Send request for episodes of "One Piece" anime -> loads data of episodes from 101 to 200
onePieceEpisodes = await jikan.GetAnimeEpisodesAsync(21, 2);
```

## AnimeEpisodes Object Properties

`GetAnimeEpisodesAsync` request return a collection od <a href="https://github.com/Ervie/jikan.net/wiki/AnimeEpisode">AnimeEpisode</a> objects.