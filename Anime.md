
## `Anime`

Anime model class.
```csharp
public class JikanDotNet.Anime : BaseJikanRequest, IMalEntity

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TimePeriod` | Aired | Assiociative keys "from" and "to" which are alternative version of AiredString in ISO8601 format. | 
| `Boolean` | Airing | Is anime currently airing. | 
| `String` | Background | Anime's background info. Return null if don't have any. | 
| `String` | Broadcast | Anime broadcast day and timings (usually JST). | 
| `String` | Duration | Anime's duration per episode. | 
| `ICollection<String>` | EndingTheme | Anime's ending themes numerically indexed with array values. | 
| `Nullable<Int32>` | Episodes | Anime's episode count. | 
| `Nullable<Int32>` | Favorites | Anime favourite count on MyAnimeList. | 
| `ICollection<MALSubItem>` | Genres | Anime's genres numerically indexed with array values. | 
| `String` | ImageURL | Anime's image URL | 
| `ICollection<MALSubItem>` | Licensors | Anime's licensors numerically indexed with array values. | 
| `String` | LinkCanonical | Anime's canonical link. | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `Nullable<Int32>` | Members | Anime members count on MyAnimeList. | 
| `ICollection<String>` | OpeningTheme | Anime's opening themes numerically indexed with array values. | 
| `Nullable<Int32>` | Popularity | Anime popularity rank on MyAnimeList. | 
| `String` | Premiered | Season and year the anime premiered. | 
| `ICollection<MALSubItem>` | Producers | Anime's producers numerically indexed with array values. | 
| `Nullable<Int32>` | Rank | Anime rank on MyAnimeList (score). | 
| `String` | Rating | Anime's age rating. | 
| `RelatedAnime` | Related | Anime's related items (anime, manga, spin offs, etc.) | 
| `Nullable<Single>` | Score | Anime's score on MyAnimeList up to 2 decimal places. | 
| `Nullable<Int32>` | ScoredBy | Number of people the anime has been scored by. | 
| `String` | Source | Anime source (e .g. "Manga" or "Original"). | 
| `String` | Status | Anime's status (e. g. "Airing"). | 
| `ICollection<MALSubItem>` | Studios | Anime's studio(s) numerically indexed with array values. | 
| `String` | Synopsis | Anime's synopsis. | 
| `String` | Title | Title of the anime. | 
| `String` | TitleEnglish | Title of the anime in English. | 
| `String` | TitleJapanese | Title of the anime in Japanese. | 
| `ICollection<String>` | TitleSynonyms | Anime's multiple titles (if any). Return null if there is none. | 
| `String` | Type | Anime type (e. g. "TV", "Movie"). | 
