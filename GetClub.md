## GetClub

Return club with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}``

### Parameters

#### GetAnime(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of the club. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for "Cowboy Bebop" club profile.
Club club = await jikan.GetClub(1);

// Output -> "Category: Anime"
Console.WriteLine("Category: " + club.Category);

// Output -> "Type: public"
Console.WriteLine("Type: " + club.Type);

// Print name of each staff member in this club
foreach (var staffMember in club.Staff)
{
	Console.WriteLine(staffMember.Name);
}
```

## Club Object Properties

`GetClub` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Club">Club</a> object. Schema:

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