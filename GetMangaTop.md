## GetMangaTop

Returns list of top manga. This method parses item data by ID from ``https://myanimelist.net/topmanga.php``

### Parameters

#### GetMangaTop()

No parameters. 

#### GetMangaTop(`Int32` page )

| Type | Name | Summary | 
| --- | --- | --- | 
| `GetMangaTop` | page | Index of page folding 50 records of top ranging (e.g. 1 will return first 50 records, 2 will return record from 51 to 100 etc.) | 

#### GetMangaTop(`TopMangaExtension` extension)

| Type | Name | Summary | 
| --- | --- | --- | 
| `TopMangaExtension` | extension | Extension for specific type of ranking. | 

#### GetMangaTop(`Int32` page, `TopMangaExtension` extension)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | page | Index of page folding 50 records of top ranging (e.g. 1 will return first 50 records, 2 will return record from 51 to 100 etc.) | 
| `TopMangaExtension` | extension | Extension for specific type of ranking. | 

### Selecting ranking type

By default, method return list of manga with highest ranking. User can change requested list type by specifying extension 
 parameter of <a href="https://github.com/Ervie/jikan.net/wiki/TopMangaExtension">TopMangaExtension</a> enum type. List of possible values:

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | Basic extension for top anime | 
| `1` | TopManga | Top manga only. | 
| `2` | TopNovel | Top novels. | 
| `3` | TopOneShot | Top one shots. | 
| `4` | TopDoujinshi | Top doujinshi. | 
| `5` | TopManhwa | Top manhwa. | 
| `6` | TopManhua | Top manhua. | 
| `7` | TopPopularity | Top manga by popularity. | 
| `8` | TopFavorite | Top manga by favoritism. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for manga ranking (highest rating).
MangaTop topMangaList = await jikan.GetMangaTop();

// Print title of each manga in the top 50
foreach (var listEntry in topMangaList.Top)
{
	Console.WriteLine(listEntry.Title);
}

// Send request for second page (positions 51-100) of manga with highest ratings.
topMangaList = await jikan.GetMangaTop(2);

// Send request for light novels with highest ratings.
topMangaList = await jikan.GetMangaTop(TopMangaExtension.TopNovel);

// Send request for second page of most popular manga.
topMangaList = await jikan.GetMangaTop(2, TopMangaExtension.TopPopularity);
```

## MangaTopProperties

`GetMangaTop` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MangaTop">MangaTop</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<MangaTopEntry>` | Top | Collection of manga entries on top list. | 

Each of properties is a collection of `MangaTopEntry`, which type for manga entry used in rankings. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/MangaTopEntry">more details</a>.