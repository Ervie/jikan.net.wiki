## `ForumTopic`

Model class for MyAnimeList forum topic.
```csharp
public class JikanDotNet.ForumTopic

```

Properties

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