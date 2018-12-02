## GetMangaNews

Returns collections of news related to mangawith given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/news``

### Parameters

#### GetMangaNews(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for "Berserk" news
MangaNews berserjNews = jikan.GetMangaNews(2).Result;

// Print date of each news
foreach (News newsEntry in news.News)
{
	Console.WriteLine(newsEntry.Date);
}
```

## MangaNewsObject Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<News>` | News | News related to anime. | 

To check `News` class schema click <a href="News">here</a>.
