## GetMangaMoreInfo

Returns additional information related to manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/moreinfo`` (if exist).

### Parameters

#### GetMangaMoreInfo(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for more info of "Berserk" manga.
MoreInfo berserkMoreInfo = jikan.GetMangaMoreInfo(2).Result;

// Output -> "Berserk: The Prototype (1988)"
Console.WriteLine("Additional info:" + moreInfo.Info);
```

## MoreInfo Object Properties

`GetMangaMoreInfo` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MoreInfo ">MoreInfo </a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Info | Extra information stored in "more info" tab. | 