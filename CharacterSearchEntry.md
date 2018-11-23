## `CharacterSearchEntry`

Model class for single result from searching character.
```csharp
public class JikanDotNet.CharacterSearchEntry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<String>` | AlternativeNames | Nicknames/alternative names of the character separated by comma. | 
| `ICollection<MALSubItem>` | Animeography | Character's animeography (without anime type). | 
| `String` | ImageURL | Character's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `ICollection<MALSubItem>` | Mangaography | Character's mangaography (without anime type). | 
| `String` | Name | Name of the character. | 
| `String` | URL | URL to character's page. | 
