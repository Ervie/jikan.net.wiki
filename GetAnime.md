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
IJikan jikan = new Jikan(true);
// Send request for "Cowboy Bebop" anime
Anime cowboyBebop = jikan.GetAnime(1).Result;

// Output -> "Cowboy Bebop"
Console.WriteLine(cowboyBebop.Title);
// Output -> "TV"
Console.WriteLine(cowboyBebop.Type);
// Output -> "R - 17+ (violence & profanity)"
Console.WriteLine(cowboyBebop.Rating);
```

## Anime Object Properties

`GetAnime` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Anime">Anime</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Anime">more details</a>.