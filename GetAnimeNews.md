## GetAnimeNews

Returns collections of news related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/news``

### Parameters

#### GetAnimeNews(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Send request for episodes of "Cowboy Bebop" pictures
AnimeNews news = jikan.GetAnimeNews(1).Result;

// Print date of each news
foreach (News newsEntry in news.News)
{
	Console.WriteLine(newsEntry.Date);
}
```

## AnimeNews Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<News>` | News | News related to anime. | 

To check `News` class schema click <a href="News">here</a>.
