## GetMangaCharactersAsync

Returns collections of characters appearing in manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/characters``

### Parameters

#### GetMangaCharactersAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga . | 

### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan();

// Send request for "Berserk" characters
var berserkCharacters = await jikan.GetMangaCharactersAsync(1);

// Print all characters names and their role (main or supporting).
foreach (var entry in berserkCharacters.Data)
{
	Console.WriteLine(entry.Character.Name + " (" + character.Role + ")");
}
```

## MangaCharacters Object Properties

`GetMangaCharactersAsync` request returns a collection of <a href="https://github.com/Ervie/jikan.net/wiki/MangaCharacter">MangaCharacter</a> object. 
