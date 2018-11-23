## GetCharacter

Return character with given MAL id. This method parses item data by ID from ``https://myanimelist.net/character/{id}``

### Parameters

#### GetCharacter(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of character. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for Lain Iwakura
Character lainIwakura = jikan.GetCharacter(2219).Result;

// List Lain's voice actresses with their respective languages
foreach (var voiceActor in lainIwakura.VoiceActors)
{
    Console.WriteLine("Name: " + voiceActor.Name + ", language: " + voiceActor.Language);
}

// List all anime in which Lain appeared
foreach (var anime in lainIwakura.Animeography)
{
    Console.WriteLine("Title: " + anime.Name);
}
```

## Character Object Properties

`GetCharacter` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Character">Character</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Character">more details</a>.