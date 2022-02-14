## GetAnimeCharactersAsync

Returns collections of characters of anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/characters``

### Parameters

#### GetAnimeCharactersAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Send request for episodes of "Cowboy Bebop" characters
var characters = async jikan.GetAnimeCharactersAsync(1);

// Print all characters names and their role (main or supporting).
foreach (var character in characters.Data)
{
	Console.WriteLine(character.Character.Name + " (" + character.Role + ")");
}
```


## AnimeCharacter Object Properties

`GetAnimeCharactersAsync` request return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/AnimeCharacter">AnimeCharacter</a> objects.
