## GetAnimeMoreInfoAsync

Returns additional information related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/moreinfo`` (if exist).

### Parameters

#### GetAnimeMoreInfoAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for more info of "Cowboy Bebop"
var moreInfo = await jikan.GetAnimeMoreInfoAsync(1);

// Output -> "Suggested Order..."
Console.WriteLine("Additional info:" + moreInfo.Data.Info);
```

## MoreInfo Object Properties

`GetAnimeMoreInfoAsync` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MoreInfo">MoreInfo </a> object. Schema: