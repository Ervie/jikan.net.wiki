## GetAnimeCharactersStaff

Returns collections of characters and staff of anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/characters``

### Parameters

#### GetAnimeEpisodes(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Send request for episodes of "Cowboy Bebop" staff and members
AnimeCharactersStaff charactersStaff = jikan.GetAnimeCharactersStaff(1).Result;

// Print all characters names and their role (main or supporting).
foreach (var character in charactersStaff.Characters)
{
	Console.WriteLine(character.Name + " (" + character.Role + ")");
}

// Print all staff members names and their position during production.
foreach (var staffMember in charactersStaff.Staff)
{
	Console.WriteLine(staffMember.Name + " (" + String.Join(", ", staffMember.Role) + ")");
}
```


## AnimeCharactersStaff Object Properties

`GetAnimeEpisodes` request return an <a href="https://github.com/Ervie/jikan.net/wiki/AnimeCharactersStaff">AnimeCharactersStaff</a> object. 

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<CharacterEntry>` | Characters | Anime's characters collection with basic information. | 
| `ICollection<StaffPositionEntry>` | Staff | Anime's staff collection with basic information. | 

`Characters` collection contains data with following schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Character's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `String` | Name | Character's name. | 
| `String` | Role | Character's role (e. g. "main", "supporting") | 
| `String` | Url | Url to character's main page. | 
| `ICollection<VoiceActorEntry>` | VoiceActors | Character's list of voice actor in this entry (anime only). | 

`Staff` collection contains data with following schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Staff's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `String` | Name | Staff's name. | 
| `ICollection<String>` | Role | Role associated with staff position. | 
| `String` | Url | Url to staff  main page. | 