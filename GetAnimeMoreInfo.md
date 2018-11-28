## GetAnimeMoreInfo

Returns additional information related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/moreinfo`` (if exist).

### Parameters

#### GetAnimeMoreInfo(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for more info of "Cowboy Bebop"
MoreInfo moreInfo = jikan.GetAnimeMoreInfo(1).Result;

// Output -> "Suggested Order..."
Console.WriteLine("Additional info:" + moreInfo.Info);
```

## MoreInfo Object Properties

`GetAnimeMoreInfo` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MoreInfo ">MoreInfo </a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Info | Extra information stored in "more info" tab. | 