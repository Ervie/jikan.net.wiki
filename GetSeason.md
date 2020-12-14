## GetSeason

Returns collections of anime previews aired in selected (by default current)to with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/season``

### Parameters

#### GetSeason()

No parameters. Return information about current season.

#### GetSeason(`Int32` year, `Seasons` season)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | year| Year of selected season. Should be a value between 1000 and 9999. | 
| `Seasons` | season| Selected season. | 

### Selecting season

`GetSeason` method without parameters return entries related to current season. It it possible to load information about other season using overloaded method. First parameter should be integer representing year - if year is invalid, i. e. not cataloged on MAL, method will return null. Second parameter is of <a href="https://github.com/Ervie/jikan.net/wiki/Seasons">Seasons</a> enum. Possible values of season parameter are:

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Spring | Spring season. | 
| `1` | Summer | Summer season. | 
| `2` | Fall | Fall season. | 
| `3` | Winter | Winter season. | 

List of valid seasons can be accessed with <a href="https://github.com/Ervie/jikan.net/wiki/GetSeasonArchive">GetSeasonArchive</a> method (which parses data 
 from ``https://myanimelist.net/anime/season/archive``).

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for current season.
Season season = await jikan.GetSeason();

// Print season basic information
Console.WriteLine("Season : " + season.SeasonYear + " " + season.SeasonName);

// Print each anime title of the season.
foreach (var seasonEntry in season.SeasonEntries)
{
	Console.WriteLine(seasonEntry.Title);
}

// Send request for Fall 2010
season = jikan.GetSeason(2010, Seasons.Fall).Result;
```

## SeasonObject Properties

`GetSeason` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Season">Season</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<AnimeSubEntry>` | SeasonEntries | Season entry for season. | 
| `String` | SeasonName | Name of the season. | 
| `Int32` | SeasonYear | Year of the season. | 
 
`AnimeSubEntry` is type for anime entry used in genres, schedules, seasons and producers request. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/AnimeSubEntry">more details</a>.
