## `Schedule`

Model class for schedule of current season.
```csharp
public class JikanDotNet.Schedule : BaseJikanRequest

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<AnimeSubEntry>` | Friday | All current season entries scheduled for Friday. | 
| `ICollection<AnimeSubEntry>` | Monday | All current season entries scheduled for Monday. | 
| `ICollection<AnimeSubEntry>` | Other | All current season entries scheduled for other days (irregular airing). | 
| `ICollection<AnimeSubEntry>` | Saturday | All current season entries scheduled for Saturday. | 
| `ICollection<AnimeSubEntry>` | Sunday | All current season entries scheduled for Sunday. | 
| `ICollection<AnimeSubEntry>` | Thursday | All current season entries scheduled for Thursday. | 
| `ICollection<AnimeSubEntry>` | Tuesday | All current season entries scheduled for Tuesday. | 
| `ICollection<AnimeSubEntry>` | Unknown | All current season entries scheduled for unknown airing. | 
| `ICollection<AnimeSubEntry>` | Wednesday | All current season entries scheduled for Wednesday. | 
