## GetManga

Return manga with given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}``

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for "Berserk" manga
Manga berserkManga = jikan.GetManga(2).Result;

// Output -> "Berserk"
Console.WriteLine(berserkManga.Title);
// Output -> "Publishing"
Console.WriteLine(berserkManga.Status);
```

### Extensions

For specific information from MyAnimeList, user can enter MangaExtension enumeration as second parameter. Possible options are following:

 <table><tr><th> </th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.None">**None**</td><td>0</td><td>Basic extension, no extra data.</td></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.Characters">**Characters**</td><td>1</td><td>Characters extension, return list of basic information about characters apeearing in the manga.</td></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.Pictures">**Pictures**</td><td>2</td><td>Pictures extension, return extra images of manga.</td></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.Stats">**Stats**</td><td>3</td><td>Statistics extension, return exact information about status and scores of manga among users.</td></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.News">**News**</td><td>4</td><td>News extension, return basic information about all news related to manga.</td></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.Forum">**Forum**</td><td>5</td><td>Forum extension, return basic information about all forum topics related to manga.</td></tr><tr><td /><td target="F:JikanDotNet.MangaExtension.MoreInfo">**MoreInfo**</td><td>6</td><td>More info extension, return extra information stored in "more info" tab of manga.</td></tr></table> 
 
```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for "Monster" manga
Manga monster = Task.Run(() => jikan.GetManga(1, MangaExtension.News)).Result;

// Output -> "11"
System.Console.WriteLine(monster.News.Count)

// Write every news' author on output
foreach (var news in monster.News)
{
	System.Console.WriteLine(news.Author);
}
```

## Manga Object Properties

<table><tr><th>Name</th><th>Description</th></tr><tr><td>Authors</td><td>
Manga's authors numerically indexed with array values.
</td></tr><tr><td>Background</td><td>
Manga's background info. Return null if don't have any.
</td></tr><tr><td>Chapters</td><td>
Manga's chapter count.
</td></tr><tr><td>Characters</td><td>
Collection of manga's characters.
</td><td>Requires "Characters" extension</td></tr><tr><td>Completed</td><td>
Number of users who labeled manga status as "completed"
</td><td>Requires "Stats" extension</td></tr><tr><td>Dropped</td><td>
Number of users who labeled manga status as "dropped"
</td><td>Requires "Stats" extension</td></tr><tr><td>Favorites</td><td>
Manga favourite count on MyAnimeList.
</td></tr><tr><td>Genres</td><td>
Manga's genres numerically indexed with array values.
</td></tr><tr><td>Images</td><td>
Manga's extra image URLs.
</td><td>Requires "Pictures" extension</td></tr><tr><td>ImageURL</td><td>
Manga's image URL
</td></tr><tr><td>LinkCanonical</td><td>
Manga's canonical link.
</td></tr><tr><td>MalId</td><td>
ID associated with MyAnimeList.
</td></tr><tr><td>Members</td><td>
Manga members count on MyAnimeList.
</td></tr><tr><td>MoreInfo</td><td>
Extra information stored in "more info" tab.
</td><td>Requires "MoreInfo" extension</td></tr><tr><td>News</td><td>
News related to manga.
</td><td>Requires "News" extension</td></tr><tr><td>OnHold</td><td>
Number of users who labeled manga status as "on hold"
</td><td>Requires "Stats" extension</td></tr><tr><td>PlanToRead</td><td>
Number of users who labeled manga status as "plan to read"
</td></tr><tr><td>Popularity</td><td>
Manga popularity rank on MyAnimeList.
</td></tr><tr><td>Published</td><td>
Assiociative keys "from" and "to" which are alternative version of PublishedString in ISO8601 format.
</td></tr><tr><td>PublishedString</td><td>
Airing string parsed from manga's page.
</td></tr><tr><td>Publishing</td><td>
Is manga currently being published..
</td></tr><tr><td>Rank</td><td>
Manga rank on MyAnimeList (score).
</td></tr><tr><td>Reading</td><td>
Number of users who labeled manga status as "reading"
</td><td>Requires "Stats" extension</td></tr><tr><td>Related</td><td>
Manga's related items (anime, manga, spin offs, etc.)
</td></tr><tr><td>Score</td><td>
Manga's score on MyAnimeList up to 2 decimal places.
</td></tr><tr><td>ScoredBy</td><td>
Number of people the manga has been scored by.
</td></tr><tr><td>ScoreStats</td><td>
Number of users who added manga to their lists.
</td><td>Requires "Stats" extension</td></tr><tr><td>Serializations</td><td>
Manga's serializations numerically indexed with array values.
</td></tr><tr><td>Status</td><td>
Manga's status (e. g. "Finished").
</td></tr><tr><td>Synopsis</td><td>
Manga's synopsis.
</td></tr><tr><td>Title</td><td>
Title of the manga.
</td></tr><tr><td>TitleEnglish</td><td>
Title of the manga in English.
</td></tr><tr><td>TitleJapanese</td><td>
Title of the manga in Japanese.
</td></tr><tr><td>TitleSynonyms</td><td>
Manga's multiple titles (if any) seperated by a comma. Return null if there is none.
</td></tr><tr><td>Topics</td><td>
Forum topics related to manga.
</td><td>Requires "Forum" extension</td></tr><tr><td>Type</td><td>
Manga type (e. g. "Manga", "Light Novel").
</td></tr><tr><td>Volumes</td><td>
Manga's volume count.
</td></tr></table> 