## GetUserProfile

Returns information about user's profile with given username. This method parses item data by username from ``https://myanimelist.net/profile/{username}``

### Parameters

#### GetUserProfile(`String` username)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | username| Username. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

UserProfile profile = await jikan.GetUserProfile("Ervelan");

// Output -> "Male"
Console.WriteLine(profile.Gender);

// Print name of each favorite character
foreach (var favoriteCharacter in profile.Favorites.Characters)
{
	Console.WriteLine(favoriteCharacter.Name);
}

// Print information about completed and watching/reading anime/manga.
Console.WriteLine("Completed " + profile.AnimeStatistics.Completed + " anime and " + profile.MangaStatistics.Completed + " manga.");
Console.WriteLine("Currently watching " + profile.AnimeStatistics.Watching + " anime and reading " + profile.MangaStatistics.Reading + " manga.");
```

## UserProfile Properties

`GetUserProfile` request return an <a href="https://github.com/Ervie/jikan.net/wiki/UserProfile">UserProfile</a> object. Schema:


| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | About | User's about section as a text. | 
| `UserAnimeStatistics` | AnimeStatistics | User's anime statistics. | 
| `Nullable<DateTime>` | Birthday | User's birthday. | 
| `UserFavoritesSection` | Favorites | User's favorite section. | 
| `String` | Gender | User's gender. | 
| `String` | ImageURL | User's image URL | 
| `Nullable<DateTime>` | Joined | Timestamp of user's account creation | 
| `Nullable<DateTime>` | LastOnline | Timestamp of user's last activity. | 
| `String` | Location | User's location. | 
| `UserMangaStatistics` | MangaStatistics | User's manga statistics. | 
| `String` | URL | User's URL | 
| `String` | Username | Username. | 
