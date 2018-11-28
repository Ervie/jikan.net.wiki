## GetAnimeEpisodes

Return collection of episodes from anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/episodes``

### Parameters

#### GetAnimeEpisodes(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

#### GetAnimeEpisodes(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 
| `Int32` | page | Number of the page. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for episodes of "Cowboy Bebop" anime
AnimeEpisodes episodes = jikan.GetAnimeEpisodes(1).Result;

// Output -> "1"
Console.WriteLine("Last page: " + episodes.EpisodesLastPage);

// Print number and English title of each episode
foreach (AnimeEpisode episode in episodes.EpisodeCollection)
{
	Console.WriteLine("Episode " + episode.Id + ", English title: " + episode.Title);
}
```

Some anime have too much episodes to send smoothly over one request. Episodes are splitted into a pages with page size of 100.

```csharp
// Send request for episodes of "One Piece" anime -> loads data of episodes from 1 to 100
AnimeEpisodes onePieceEpisodes = jikan.GetAnimeEpisodes(21).Result;

// Send request for episodes of "One Piece" anime -> loads data of episodes from 1 to 100
onePieceEpisodes = jikan.GetAnimeEpisodes(21,1).Result;

// Send request for episodes of "One Piece" anime -> loads data of episodes from 101 to 200
onePieceEpisodes = jikan.GetAnimeEpisodes(21, 2).Result;
```

## AnimeEpisodes Object Properties

`GetAnimeEpisodes` request return an <a href="https://github.com/Ervie/jikan.net/wiki/AnimeEpisodes">AnimeEpisodes</a> object. 

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<AnimeEpisode>` | EpisodeCollection | Anime's episode collection with basic information. | 
| `Int32` | EpisodesLastPage | Last page of episodes' list. | 

Most important information is hidden in `EpisodeCollection`, which is collection of <a href="https://github.com/Ervie/jikan.net/wiki/AnimeEpisode">AnimeEpisode</a> object.

| Type | Name | Summary | 
| --- | --- | --- | 
| `TimePeriod` | Aired | Date when episode aired at first. | 
| `String` | EpisodeNumber | Episode number as a string. | 
| `Nullable<Boolean>` | Filler | Is the episode filler. | 
| `String` | ForumUrl | URL to the forum topic of the episode. | 
| `Int64` | Id | ID associated with MyAnimeList. | 
| `Nullable<Boolean>` | Recap | Is the episode recap. | 
| `String` | Title | Title of the episode. | 
| `String` | TitleEnglish | Title of the anime in romanji. | 
| `String` | TitleJapanese | Title of the anime in Japanese. | 
| `String` | VideoUrl | URL to the video of the episode. | 