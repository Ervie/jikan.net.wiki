## GetMangaForumTopicsAsync

Returns collections of forum topics related to manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/forum``

### Parameters

#### GetMangaForumTopicsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 

### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan(true);

// Send request for forum topics of "Berserk" manga.
var response = await jikan.GetMangaForumTopicsAsync(2);

// Post each topic title and date of creation
foreach (var topic in response.Topics)
{
	Console.WriteLine(topic.Title + ", created: " + topic.Date);
}
```

## ForumTopics Object Properties

`GetMangaForumTopicsAsync` request return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/ForumTopic">ForumTopic</a> object. 