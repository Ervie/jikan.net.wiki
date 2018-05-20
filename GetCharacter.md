## GetCharacter

Return character with given MAL id. This method parses item data by ID from ``https://myanimelist.net/character/{id}``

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

### Extensions

For specific information from MyAnimeList, user can enter CharacterExtension enumeration as second parameter. Possible options are following:

 <table><tr><th> </th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:JikanDotNet.CharacterExtension.None">**None**</td><td>0</td><td>Basic extension, no extra data.</td></tr><tr><td /><td target="F:JikanDotNet.CharacterExtension.Pictures">**Pictures**</td><td>1</td><td>Pictures extension, return extra images of character.</td></tr></table> 

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

Character kirimaSharo = Task.Run(() => jikan.GetCharacter(94947, CharacterExtension.Pictures)).Result;

// Output -> "8"
Console.WriteLine(kirimaSharo.Images.Count);
```
## Character Object Properties

<table><tr><th> </th><th>Name</th><th>Description</th>
</tr><tr><td>About</td><td>
About character
</td></tr><tr><td>Animeography</td><td>
Character's animeography.
</td></tr><tr><td>Images</td><td>
Character's extra image URLs.
</td><td>Requires "Pictures" exntension.</tr><tr><td>ImageURL</a></td><td>
Character's image URL
</td></tr><tr><td>LinkCanonical</td><td>
Character's canonical link.
</td></tr><tr><td>MalId</td><td>
ID associated with MyAnimeList.
</td></tr><tr><td>Mangaography</td><td>
Character's mangaography.
</td></tr><tr><td>MemberFavorites</td><td>
Character favourite count on MyAnimeList.
</td></tr><tr><td>Name</td><td>
Character's name.
</td></tr><tr><td>NameKanji</td><td>
Character's name in kanji.
</td></tr><tr><td>Nicknames</td><td>
Character's nicknames.
</td></tr><tr><td>VoiceActors</td><td>
Character's voice actors.
</td></tr></table> 