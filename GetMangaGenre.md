## GetMangaGenre

Returns information about manga genre. This method parses item data by ID from ``https://myanimelist.net/manga/genre/{ID}/``

### Parameters

#### GetMangaGenre(`Int32` genreId)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | genreId | Id of the searched genre. | 

#### GetMangaGenre(`GenreSearch` genre)

| Type | Name | Summary | 
| --- | --- | --- | 
| `GenreSearch` | genre | Searched genre. | 

#### GetMangaGenre(`Int32` genreId, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | genreId | Id of the searched genre. | 
| `Int32` | page | Index of page folding 100 records of top ranging (e.g. 1 will return first 100 records, 2 will return record from 101 to 200 etc.) | 

#### GetMangaGenre(`GenreSearch` genre, `Int32` page)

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

// Send request for mecha genre (and first 100 mecha manga snippets)
MangaGenre mangaGenre = await jikan.GetMangaGenre(18);

// Output -> "Mecha"
Console.WriteLine(mangaGenre.Metadata.Name);

// Print title of each of the first 100 mecha manga
foreach (var anime in mangaGenre.Manga)
{
	Console.WriteLine(anime.Title);
}

// Send request for mecha genre (mecha manga snippets on positions 101-200)
mangaGenre = await jikan.GetMangaGenre(18, 2);

// Send request for samurai manga genre (and first 100 samurai manga snippets)
mangaGenre = await jikan.GetMangaGenre(GenreSearch.Samurai);

// Send request for sports genre (sports manga snippets on positions 201-300)
mangaGenre = await jikan.GetMangaGenre(GenreSearch.Sports, 3);
```

## MangaGenre Properties

`GetMangaGenre` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MangaGenre">MangaGenre</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<MangaSubEntry>` | Manga | List of manga with assigned genre. | 
| `MALSubItem` | Metadata | Metadata about genre. | 
| `Int32` | TotalCount | Total count of manga or manga with assigned | 

Each of properties is a collection of `MangaSubEntry`, which type for anime entry used in genres, schedules, seasons and magazines requests. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/MangaSubEntry">more details</a>.

`Metadata` contains basic information about genre, such as name and mal id. Check schema of <a href="https://github.com/Ervie/jikan.net/wiki/MALSubItem">MALSubItem here</a>.