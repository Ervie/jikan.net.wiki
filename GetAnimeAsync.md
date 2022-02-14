## GetAnime

Return anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}``

### Parameters

#### GetAnime(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();
// Send request for "Cowboy Bebop" anime
var cowboyBebop = await jikan.GetAnimeAsync(1);

// Output -> "Cowboy Bebop"
Console.WriteLine(cowboyBebop.Data.Title);
// Output -> "TV"
Console.WriteLine(cowboyBebop.Data.Type);
// Output -> "R - 17+ (violence & profanity)"
Console.WriteLine(cowboyBebop.Data.Rating);
```

## Anime Object Properties

`GetAnimeAsync` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Anime">Anime</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Anime">more details</a>.