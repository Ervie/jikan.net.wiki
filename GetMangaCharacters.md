## GetMangaCharacters

Returns collections of characters appearing in manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/characters``

### Parameters

#### GetMangaCharacters(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga . | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for "Berserk" characters
MangaCharacters berserkCharacters = jikan.GetMangaCharacters(1).Result;

// Print all characters names and their role (main or supporting).
foreach (var character in berserkCharacters.Characters)
{
	Console.WriteLine(character.Name + " (" + character.Role + ")");
}
```

## MangaCharacters Object Properties

`GetMangaCharacters` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MangaCharacters">MangaCharacters</a> object. 

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<CharacterEntry>` | Characters | Manga characters collection with basic information. | 

`Characters` collection contains data with following schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Character's image URL | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `String` | Name | Character's name. | 
| `String` | Role | Character's role (e. g. "main", "supporting") | 
| `String` | Url | Url to character's main page. | 
| `ICollection<VoiceActorEntry>` | VoiceActors | Character's list of voice actor in this entry (anime only). | 

Note that the schema is identical as in the `GetAnimeCharactersStaff` collection of characters, but in this case `VoiceActors` collection will be `null`.