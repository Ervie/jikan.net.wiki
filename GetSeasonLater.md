## GetSeasonLater

Returns collections of anime previews aired for titles without airing date. This method parses item data by ID from ``https://myanimelist.net/anime/season/later``

### Parameters

#### GetSeason()

No parameters. Return information about "later" season.

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for "Later" season
Season seasonLater = await jikan.GetSeasonLater();

// Print season basic information
// Output -> "Season : Later" (season year is null!)
Console.WriteLine("Season : " + seasonLater.SeasonYear + " " + seasonLater.SeasonName);

// Print each anime title.
foreach (var seasonEntry in seasonLater.SeasonEntries)
{
	Console.WriteLine(seasonEntry.Title);
}
```

## SeasonObject Properties

`GetSeason` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Season">Season</a> object. Schema:

| Type | Name | Summary | Remarks |
| --- | --- | --- | --- |
| `ICollection<AnimeSubEntry>` | SeasonEntries | Season entry for season. | 
| `String` | SeasonName | Name of the season. | 
| `Int32` | SeasonYear | Year of the season. | Always `null` in case of "Later" season. |
 
`AnimeSubEntry` is type for anime entry used in genres, schedules, seasons and producers request. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/AnimeSubEntry">more details</a>.
