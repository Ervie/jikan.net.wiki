## GetMangaNews

Returns collections of news related to manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/news``

### Parameters

#### GetMangaNewsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 


### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan();

// Send request for "Berserk" news
var data = await jikan.GetMangaNews(2);

// Print date of each news
foreach (var news in data)
{
	Console.WriteLine(news.Date);
}
```

## MangaNewsObject Properties

This method return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/News">News</a> objects.
