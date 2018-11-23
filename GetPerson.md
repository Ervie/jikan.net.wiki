## GetPerson

Return person with given MAL id. This method parses item data by ID from ``https://myanimelist.net/person/{id}``

### Parameters

#### GetPerson(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of person. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for Hayao Miyazaki
Person hayaoMiyazaki = jikan.GetPerson(1870).Result;

// List Miyazaki anime on output
foreach (var staffPosition in hayaoMiyazaki.AnimeStaffPositions)
{
    Console.WriteLine("Anime: " + staffPosition.Anime.Name + ", role: " + staffPosition.Role);
}
```
## Person Object Properties

`GetPerson` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Person">Person</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Person">more details</a>.