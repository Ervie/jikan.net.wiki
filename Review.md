## `Review`

Model class for base review.
```csharp
public class JikanDotNet.Review
    : IMalEntity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content | Review's content. | 
| `Nullable<DateTime>` | Date | Date of review creation. | 
| `Nullable<Int32>` | HelpfulCount | Number of times the review was marked as helpful. | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `String` | URL | Review's URL. | 