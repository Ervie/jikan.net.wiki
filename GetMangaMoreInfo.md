## GetMangaMoreInfoAsync

Returns additional information related to manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/moreinfo`` (if exist).

### Parameters

#### GetMangaMoreInfoAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 

### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan();

// Send request for more info of "Berserk" manga.
var berserkMoreInfo = await jikan.GetMangaMoreInfoAsync(2);

// Output -> "Berserk: The Prototype (1988)"
Console.WriteLine("Additional info:" + moreInfo.Info);
```

## MoreInfo Object Properties

`GetMangaMoreInfoAsync` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MoreInfo">MoreInfo </a> object.