## SearchManga

Returns list of results related to search. This method parses item data by query from ``https://myanimelist.net/manga.php``. Returned list is paged with page size equal 50 manga entries.

### Parameters

#### SearchManga(`String` query)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | query | Search query. | 

#### SearchManga(`String` query, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | query | Search query. | 
| `Int32` | page | Index of page folding 50 records of top ranging (e.g. 1 will return first 50 records, 2 will return record from 51 to 100 etc.) | 

#### SearchManga(`String` query, `MangaSearchConfig` searchConfig)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | query | Search query. | 
| `MangaSearchConfig` | searchConfig | List of result related to search query. | 

#### SearchManga(`MangaSearchConfig` searchConfig)

| Type | Name | Summary | 
| --- | --- | --- | 
| `MangaSearchConfig` | searchConfig | List of result related to search query. | 

#### SearchManga(`MangaSearchConfig` searchConfig, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `MangaSearchConfig` | searchConfig | List of result related to search query. | 
| `Int32` | page | Index of page folding 50 records of top ranging (e.g. 1 will return first 50 records, 2 will return record from 51 to 100 etc.) | 

#### SearchManga(`String` query, `Int32` page, `MangaSearchConfig` searchConfig)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | query | Search query. | 
| `Int32` | page | Index of page folding 50 records of top ranging (e.g. 1 will return first 50 records, 2 will return record from 51 to 100 etc.) | 
| `MangaSearchConfig` | searchConfig | List of result related to search query. | 

### Filtering

By default `SearchManga` search in all accessible manga. It is possible to filter returned entries using overload method  by defining `MangaSearchConfig` object and passing it to `SearchManga` method. Schema: 

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTime>` | EndDate | Filter end date of results. | 
| `Boolean` | GenreIncluded | If true, search manga of genres included in Genres. If false, exlude genres included from Genres from search result. | 
| <a href="https://github.com/Ervie/jikan.net/wiki/MangaGenreSearch">`ICollection<MangaGenreSearch>`</a> | Genres | Genres to seach/exclude. | 
| <a href="https://github.com/Ervie/jikan.net/wiki/AgeRating">`AgeRating`</a> | Rating | Age rating. | 
| `Nullable<Int32>` | Score | Minimum score results (1-10). | 
| `Nullable<DateTime>` | StartDate | Filter start date of results. | 
| <a href="https://github.com/Ervie/jikan.net/wiki/AiringStatus">`AiringStatus`</a> | Status | Current status. | 
| <a href="https://github.com/Ervie/jikan.net/wiki/MangaType">`MangaType`</a> | Type | Manga type of searched result; | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request to search manga with "berserk" key word
MangaSearchResult mangaSearchResult = await jikan.SearchManga("berserk");

// Print title of the first result
// Output -> "Berserk"
Console.WriteLine(mangaSearchResult.Results.First().Title);

// Send request to search manga with "gundam" key word, second page of results
mangaSearchResult = await jikan.SearchManga("gundam", 2);

MangaSearchConfig mangaSearchConfig = new MangaSearchConfig()
{
	Type = MangaType.Novel,
	Score = 5
};

// Send request to search manga with "gundam" key word, novel/light novel with score bigger than 5 only.
mangaSearchResult = await jikan.SearchManga("gundam", mangaSearchConfig);

mangaSearchConfig = new MangaSearchConfig()
{
	Genres = { MangaGenreSearch.Mecha, MangaGenreSearch.Adventure },
	GenreIncluded = true
};

// Send request to search manga with "samurai" key word, with Mecha and/or adventure genre.
mangaSearchResult = await jikan.SearchManga("samurai", mangaSearchConfig);

mangaSearchConfig = new MangaSearchConfig()
{
	Genres = { MangaGenreSearch.Ecchi, MangaGenreSearch.Game },
	GenreIncluded = false
};

// Send request for search manga with "samurai" key word, without ecchi and/or game genre.
mangaSearchResult = await jikan.SearchManga("samurai", mangaSearchConfig);

mangaSearchConfig = new MangaSearchConfig()
{
	Rating = AgeRating.RX
};

// Send request to search adult manga only
mangaSearchResult = await jikan.SearchManga(mangaSearchConfig);

// Send request to search adult manga only, second page of results
mangaSearchResult = await jikan.SearchManga(mangaSearchConfig, 2);

// Send request for search manga with "samurai" key word, adult manga only, second page of results
mangaSearchResult = await jikan.SearchManga("samurai", 2, mangaSearchConfig);
```

## MangaSearchResult ResultProperties

`SearchManga` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MangaSearchResult">MangaSearchResult</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Int32>` | ResultLastPage | Index of the last page. | 
| `ICollection<MangaSearchEntry>` | Results | List of search results. | 

`Results` is a collection of `MangaSearchEntry` objects. Schema: 

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Chapters | Number of published chapters. | 
| `String` | Description | Manga's description. | 
| `Nullable<DateTime>` | EndDate | Datetime when manga ended publishing. | 
| `String` | ImageURL | Manga's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `Nullable<Int32>` | Members | Manga members count on MyAnimeList. | 
| `Boolean` | Publishing | Is manga currently publishing. | 
| `Nullable<Single>` | Score | Manga's score on MyAnimeList up to 2 decimal places. | 
| `Nullable<DateTime>` | StartDate | Datetime when manga started publishing. | 
| `String` | Title | Title of the manga. | 
| `String` | Type | Manga type (e. g. "TV", "Movie"). | 
| `String` | URL | URL to manga's page. | 
| `Nullable<Int32>` | Volumes | Manga's episode count. | 