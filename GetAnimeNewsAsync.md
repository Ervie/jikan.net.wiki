## GetAnimeNewsAsync

Returns collections of news related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/news``

### Parameters

#### GetAnimeNewsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Send request for episodes of "Cowboy Bebop" pictures
var news = await jikan.GetAnimeNewsAsync(1);

// Print date of each news
foreach (var newsEntry in news.Data)
{
	Console.WriteLine(newsEntry.Date);
}
```

## AnimeNews Object Properties

This method return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/News">News</a> objects.
