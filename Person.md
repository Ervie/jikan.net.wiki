## `Person`

Person model class.
```csharp
public class JikanDotNet.Person : BaseJikanRequest, IMalEntity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<String>` | AlternativeName | Person's alternate names. | 
| `ICollection<AnimeStaffPosition>` | AnimeStaffPositions | Person's anime staff positions. | 
| `Nullable<DateTime>` | Birthday | Person's birthday. | 
| `String` | FamilyName | Person's family name. | 
| `String` | GivenName | Person's given name.. | 
| `String` | ImageURL | Person's image URL | 
| `String` | LinkCanonical | Person's canonical link. | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `Nullable<Int32>` | MemberFavorites | Person's favourite count on MyAnimeList. | 
| `String` | More | More information about person. | 
| `String` | Name | Person's name. | 
| `ICollection<PublishedManga>` | PublishedManga | Person's published manga. | 
| `ICollection<VoiceActingRole>` | VoiceActingRoles | Person's voice acting roles. | 
| `String` | WebsiteUrl | Person's website URL. | 
