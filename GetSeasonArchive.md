## GetSeasonArchive

Returns list of availaible season to query with <a href="https://github.com/Ervie/jikan.net/wiki/GetSeason">GetSeason</a> 
 method. This method parses item data by ID from ``https://myanimelist.net/anime/season/archive``

### Parameters

#### GetSeasonArchive()

This method does not accept any parameters.

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for season archives
SeasonArchives seasonArchive =  await jikan.GetSeasonArchive();

// Print all available years with their available seasons
foreach (var archive in seasonArchive.Archives)
{
	Console.WriteLine("Year: " + archive.Year + ", available seasons: " + string.Join(", ", archive.Season));
}
```

## SeasonArchives Properties

`GetSeasonArchive` request return an <a href="https://github.com/Ervie/jikan.net/wiki/SeasonArchives">SeasonArchives</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<SeasonArchive>` | Archives | Season entry for season. | 
 
`SeasonArchive` is containing information about single year. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<Seasons>` | Season | Collection of available seasons in year to query. | 
| `Int32` | Year | Available year to query. | 
