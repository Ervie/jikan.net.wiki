## GetProducer

Returns information about producer with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/producer/{ID}/``

### Parameters

#### GetProducer(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of the producer. | 

#### GetProducer(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id| MAL id of the producer. | 
| `Int32` | page | Index of page folding 100 records of top ranging (e.g. 1 will return first 100 records, 2 will return record from 101 to 200 etc.) | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for KyotoAnimation
Producer producer = await jikan.GetProducer(2);

// Output -> "Kyoto Animation"
Console.WriteLine(producer.Metadata.Name);

// Print title of each anime of the first 100 anime made by Kyoto Animation
foreach (var anime in producer.Anime)
{
	Console.WriteLine(anime.Title);
}
			
// Send request for "Studio Pierrot" (and their anime listed on positions 101-200)
producer = await jikan.GetProducer(1, 2);
```

## Producer Properties

`GetProducer` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Producer">Producer</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<AnimeSubEntry>` | Anime | List of anime published by producer. | 
| `MALSubItem` | Metadata | Metadata about producer. | 

`Anime` is a collection of `AnimeSubEntry`, which type for anime entry used in genres, schedules, seasons and producer requests. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/AnimeSubEntry">more details</a>.

`Metadata` contains basic information about producer, such as name and mal id. Check schema of <a href="https://github.com/Ervie/jikan.net/wiki/MALSubItem">MALSubItem here</a>.