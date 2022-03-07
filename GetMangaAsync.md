## GetManga

Return manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}``

### Parameters

#### GetMangaAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 

### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan();
// Send request for "Berserk" manga
var berserkManga = await jikan.GetMangaAsync(2);

// Output -> "Berserk"
Console.WriteLine(berserkManga.Data.Title);
// Output -> "Publishing"
Console.WriteLine(berserkManga.Data.Status);
```

## Manga Object Properties

`GetMangaAsync` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Manga">Manga</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Manga">more details</a>.