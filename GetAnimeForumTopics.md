## GetAnimeForumTopics

Returns collections of forum topics related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/forum``

### Parameters

#### GetAnimeForumTopics(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for forum topics of "Cowboy Bebop"
ForumTopics forumTopics = jikan.GetAnimeForumTopics(1).Result;

// Post each topic title and date of creation
foreach (var topic in forumTopics.Topics)
{
	Console.WriteLine(topic.Title + ", created:" + topic.DatePosted);
}
```

## GetAnimeForumTopics Object Properties

`GetAnimeForumTopics` request return an <a href="https://github.com/Ervie/jikan.net/wiki/ForumTopics">ForumTopics</a> object. 

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<ForumTopic>` | Topics | Forum topics related to anime. | 

`Topics` is a collection of <a href="https://github.com/Ervie/jikan.net/wiki/ForumTopic">ForumTopic</a> objects.

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AuthorName | Topic's author username. | 
| `String` | AuthorURL | URL to profile of topic author. | 
| `Nullable<DateTime>` | DatePosted | Date of topic start. | 
| `ForumPostSnippet` | LastPost | Basic information about last post in the topic. | 
| `Nullable<Int32>` | Replies | Number of replies. | 
| `String` | Title | Topic's title. | 
| `Nullable<Int64>` | TopicId | Topic's MyAnimeList Id. | 
| `String` | Url | Topic's URL. | 