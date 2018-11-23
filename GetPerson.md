## GetPerson

Return person with given MAL id. This method parses item data by ID from ``https://myanimelist.net/person/{id}``

### Parameters

#### GetPerson(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of person. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for Hayao Miyazaki
Person hayaoMiyazaki = jikan.GetPerson(1870).Result;

// List Miyazaki anime on output
foreach (var staffPosition in hayaoMiyazaki.AnimeStaffPositions)
{
    Console.WriteLine("Anime: " + staffPosition.Anime.Name + ", role: " + staffPosition.Role);
}
```
## Person Object Properties

<table><tr><th>Name</th><th>Description</th><th>Additional information</th>
</tr><tr><td>AlternativeName</td><td>
Person's alternate names.
</td></tr><tr><td>AnimeStaffPositions</td><td>
Person's anime staff positions.
</td></tr><tr><td>Birthday</td><td>
Person's birthday.
</td></tr><tr><td>FamilyName</td><td>
Person's family name.
</td></tr><tr><td>GivenName</td><td>
Person's given name..
</td></tr><tr><td>Images</td><td>
Person's extra image URLs.
</td><td>Requires "Pictures" extension.</td></tr><tr><td>ImageURL/td><td>
Person's image URL
</td></tr><tr><td>LinkCanonical</td><td>
Person's canonical link.
</td></tr><tr><td>MalId</td><td>
ID associated with MyAnimeList.
</td></tr><tr><td>MemberFavorites</td><td>
Person's favourite count on MyAnimeList.
</td></tr><tr><td>More</td><td>
More information about person.
</td></tr><tr><td>Name</td><td>
Person's name.
</td></tr><tr><td>PublishedManga</td><td>
Person's published manga.
</td></tr><tr><td>VoiceActingRoles</td><td>
Person's voice acting roles.
</td></tr><tr><td>WebsiteUrl</td><td>
Person's website URL.
</td></tr></table> 

## Person Object Properties

`GetPerson` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Person">Person</a> object. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/Person">more details</a>.