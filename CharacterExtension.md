## `CharacterEntry`

Model class for anime/manga staff position.
```csharp
public class JikanDotNet.CharacterEntry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Character's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `String` | Name | Character's name. | 
| `String` | Role | Character's role (e. g. "main", "supporting") | 
| `String` | Url | Url to character's main page. | 
| `ICollection<VoiceActorEntry>` | VoiceActors | Character's list of voice actor in this entry (anime only). | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | Overriden ToString method. | 
