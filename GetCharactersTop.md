## GetCharactersTop

Returns list of most popular characters. This method parses item data by ID from ``https://myanimelist.net/character.php``

### Parameters

#### GetCharactersTop()

No parameters. 

#### GetCharactersTop(`Int32` page )

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | page | Index of page folding 50 records of top ranging (e.g. 1 will return first 50 records, 2 will return record from 51 to 100 etc.) | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for most popular characters on MAL
CharactersTop topCharacterList = await jikan.GetCharactersTop();

// Print rank and name of each character in top 50.
foreach (var listEntry in topCharacterList.Top)
{
	Console.WriteLine(listEntry.Rank + ". " + listEntry.Name);
}

// Send request for second page (positions 51 - 100) of most popular characters.
topCharacterList = await jikan.GetCharactersTop(2);
```

## CharactersTop Properties

`GetCharactersTop` request return an <a href="https://github.com/Ervie/jikan.net/wiki/CharactersTop">CharactersTop</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<CharacterTopEntry>` | Top | Collection of characters entries on top list. | 

Each of properties is a collection of `CharacterTopEntry`, which type for character entry used in rankings. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/CharacterTopEntry">more details</a>.