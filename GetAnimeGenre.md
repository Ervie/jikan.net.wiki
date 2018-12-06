## GetAnimeGenre

Returns information about anime genre. This method parses item data by ID from ``https://myanimelist.net/anime/genre/{ID}/``

### Parameters

#### GetAnimeGenre(`Int32` genreId)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | genreId | Id of the searched genre. | 

#### GetAnimeGenre(`GenreSearch` genre)

| Type | Name | Summary | 
| --- | --- | --- | 
| `GenreSearch` | genre | Searched genre. | 

#### GetAnimeGenre(`Int32` genreId, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | genreId | Id of the searched genre. | 
| `Int32` | page | Index of page folding 100 records of top ranging (e.g. 1 will return first 100 records, 2 will return record from 101 to 200 etc.) | 

#### GetAnimeGenre(`GenreSearch` genre, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `GenreSearch` | genre | Searched genre. | 
| `Int32` | page | Index of page folding 100 records of top ranging (e.g. 1 will return first 100 records, 2 will return record from 101 to 200 etc.) | 

### Selecting genre

User can access information about genre using either MAL id or `GenreSearch` enum value. List of possible enum values are listed in <a href="https://github.com/Ervie/jikan.net/wiki/GenreSearch">GenreSearch schema</a>.

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for mecha genre (and first 100 mecha anime snippets)
AnimeGenre animeGenre = await jikan.GetAnimeGenre(18);

// Output -> "Mecha"
Console.WriteLine(animeGenre.Metadata.Name);

// Print title of each of the first 100 mecha anime
foreach (var anime in animeGenre.Anime)
{
	Console.WriteLine(anime.Title);
}

// Send request for mecha genre (mecha anime snippets on positions 101-200)
animeGenre = await jikan.GetAnimeGenre(18, 2);

// Send request for samurai anime genre (and first 100 samurai anime snippets)
animeGenre = await jikan.GetAnimeGenre(GenreSearch.Samurai);

// Send request for sports genre (sports anime snippets on positions 201-300)
animeGenre = await jikan.GetAnimeGenre(GenreSearch.Sports, 3);
```

## AnimeGenre Properties

`GetAnimeGenre` request return an <a href="https://github.com/Ervie/jikan.net/wiki/AnimeGenre">AnimeGenre</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<AnimeSubEntry>` | Anime | List of anime with assigned genre. | 
| `MALSubItem` | Metadata | Metadata about genre. | 
| `Int32` | TotalCount | Total count of anime with assigned | 

Each of properties is a collection of `AnimeSubEntry`, which type for anime entry used in genres, schedules, seasons and producers requests. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/AnimeSubEntry">more details</a>.

`Metadata` contains basic information about genre, such as name and mal id. Check schema of <a href="https://github.com/Ervie/jikan.net/wiki/MALSubItem">MALSubItem here</a>.