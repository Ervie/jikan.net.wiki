## `Club`

Club profile model class.
```csharp
public class JikanDotNet.Club
    : BaseJikanRequest, IMalEntity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<MALSubItem>` | AnimeRelations | Club's anime relations. | 
| `String` | Category | Club's category (Anime/Manga/Japan etc.) | 
| `ICollection<MALSubItem>` | CharacterRelations | Club's character relations. | 
| `Nullable<DateTime>` | Created | Club's date of creation. | 
| `String` | ImageURL | Club's image URL. | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `ICollection<MALSubItem>` | MangaRelations | Club's manga relations. | 
| `Nullable<Int32>` | MembersCount | Club's members count. | 
| `Nullable<Int32>` | PicturesCount | Club's pictures count. | 
| `ICollection<MALSubItem>` | Staff | Club's staff. | 
| `String` | Title | Title of the club. | 
| `String` | Type | Club's type (public/private). | 
| `String` | URL | Club's URL. | 