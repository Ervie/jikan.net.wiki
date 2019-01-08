## GetAnimeUserUpdates

Returns collection of anime user updates. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/{title}/stats``

### Parameters

#### GetAnimeUserUpdates(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

#### GetAnimeUserUpdates(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 
| `Int32` | page | Index of page folding 75 records (e.g. 1 will return first 75 records, 2 will return record from 76 to 150 etc.) | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for user updates of "Cowboy Bebop" anime
AnimeUserUpdates bebopUpdates = await jikan.GetAnimeUserUpdates(1);

// Print username and number of seen episodes for each update
foreach (var update in bebopUpdates.Updates)
{
	Console.WriteLine("User " + update.Username + " seen " + update.EpisodesSeen + " of " + update.EpisodesTotal + " episodes.");
}

// Send request for user updates of "Cowboy Bebop" anime, second page
bebopUpdates = await jikan.GetAnimeUserUpdates(1, 2);
```

## AnimeUserUpdates Object Properties

`GetAnimeUserUpdates` request return an <a href="https://github.com/Ervie/jikan.net/wiki/AnimeUserUpdates">AnimeUserUpdates</a> object, which contains collection of `AnimeUserUpdate` object. Schema of the latter:

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTime>` | Date | Date ofd the update. | 
| `Nullable<Int32>` | EpisodesSeen | Amount of episodes seen by the user. | 
| `Nullable<Int32>` | EpisodesTotal | Total amount of the episodes. | 
| `String` | ImageURL | User's image URL | 
| `Nullable<Int32>` | Score | User's score. | 
| `String` | Status | Status (reading, watching, completed, etc.) | 
| `String` | URL | User's URL | 
| `String` | Username | Username. | 