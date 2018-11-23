## GetManga

Return manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}``

### Parameters

#### GetManga(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for "Berserk" manga
Manga berserkManga = jikan.GetManga(2).Result;

// Output -> "Berserk"
Console.WriteLine(berserkManga.Title);
// Output -> "Publishing"
Console.WriteLine(berserkManga.Status);
```

## Manga Object Properties

`GetManga` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Manga">Manga</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Manga">more details</a>.