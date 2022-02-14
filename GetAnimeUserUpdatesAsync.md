## GetAnimeUserUpdatesAsync

Returns collection of anime user updates. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/{title}/stats``

### Parameters

#### GetAnimeUserUpdatesAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

#### GetAnimeUserUpdatesAsync(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 
| `Int32` | page | Index of page folding 75 records (e.g. 1 will return first 75 records, 2 will return record from 76 to 150 etc.) | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for user updates of "Cowboy Bebop" anime
var bebopUpdates = await jikan.GetAnimeUserUpdatesAsync(1);

// Print username and number of seen episodes for each update
foreach (var update in bebopUpdates.Data)
{
	Console.WriteLine("User " + update.User.Username + " seen " + update.EpisodesSeen + " of " + update.EpisodesTotal + " episodes.");
}

// Send request for user updates of "Cowboy Bebop" anime, second page
bebopUpdates = await jikan.GetAnimeUserUpdates(1, 2);
```

## AnimeUserUpdates Object Properties

`GetAnimeUserUpdates` request return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/AnimeUserUpdate">AnimeUserUpdate</a> objects.