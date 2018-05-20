## GetPerson

Return person with given MAL id. This method parses item data by ID from ``https://myanimelist.net/person/{id}``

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

### Extensions

For specific information from MyAnimeList, user can enter PersonExtension enumeration as second parameter. Possible options are following:

 <table><tr><th> </th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:JikanDotNet.PersonExtension.None">**None**</td><td>0</td><td>Basic extension, no extra data.</td></tr><tr><td /><td target="F:JikanDotNet.PersonExtension.Pictures">**Pictures**</td><td>1</td><td>Pictures extension, return extra images of person.</td></tr></table> 


```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

Person norioWakamoto = Task.Run(() => jikan.GetPerson(84, PersonExtension.Pictures)).Result;

// Output -> "4"
Console.WriteLine(norioWakamoto.Images.Count);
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