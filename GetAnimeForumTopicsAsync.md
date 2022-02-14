## GetAnimeForumTopicsAsync

Returns collections of forum topics related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/forum``

### Parameters

#### GetAnimeForumTopicsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();
// Send request for forum topics of "Cowboy Bebop"
var forumTopics = await jikan.GetAnimeForumTopicsAsync(1);

// Post each topic title and date of creation
foreach (var topic in forumTopics.Data)
{
	Console.WriteLine(topic.Title + ", created:" + topic.Date);
}
```

## GetAnimeForumTopicsAsync Object Properties

`GetAnimeForumTopicsAsync` request return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/ForumTopic">ForumTopic</a> object. 