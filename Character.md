## `Character`

Character model class.
```csharp
public class JikanDotNet.Character : BaseJikanRequest, IMalEntity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | About | About character | 
| `ICollection<MALImageSubItem>` | Animeography | Character's animeography. | 
| `String` | ImageURL | Character's image URL | 
| `String` | LinkCanonical | Character's canonical link. | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `ICollection<MALImageSubItem>` | Mangaography | Character's mangaography. | 
| `Nullable<Int32>` | MemberFavorites | Character favourite count on MyAnimeList. | 
| `String` | Name | Character's name. | 
| `String` | NameKanji | Character's name in kanji. | 
| `ICollection<String>` | Nicknames | Character's nicknames. | 
| `ICollection<VoiceActorEntry>` | VoiceActors | Character's voice actors. | 
