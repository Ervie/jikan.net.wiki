## GetAnime

Return anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}``

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for "Cowboy Bebop" anime
Anime cowboyBebop = jikan.GetAnime(1).Result;

// Output -> "Cowboy Bebop"
Console.WriteLine(cowboyBebop.Title);
// Output -> "TV"
Console.WriteLine(cowboyBebop.Type);
// Output -> "R - 17+ (violence & profanity)"
Console.WriteLine(cowboyBebop.Rating);
```

### Extensions

For specific information from MyAnimeList, user can enter AnimeExtension enumeration as second parameter. Possible options are following:

 <table><tr><th> </th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.None">**None**</td><td>0</td><td>Basic extension, no extra data.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.Episodes">**Episodes**</td><td>1</td><td>Episodes extension, return data from "episodes" tab.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.CharactersStaff">**CharactersStaff**</td><td>2</td><td>Characters and staff extension, return list of basic information about characters appearing in the anime.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.Pictures">**Pictures**</td><td>3</td><td>Pictures extension, return extra images of anime.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.Videos">**Videos**</td><td>4</td><td>Pictures extension, return information of videos related to anime.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.Stats">**Stats**</td><td>5</td><td>Statistics extension, return exact information about status and scores of anime among users.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.News">**News**</td><td>6</td><td>News extension, return basic information about all news related to manga.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.Forum">**Forum**</td><td>7</td><td>Forum extension, return basic information about all forum topics related to anime.</td></tr><tr><td /><td target="F:JikanDotNet.AnimeExtension.MoreInfo">**MoreInfo**</td><td>8</td><td>More info extension, return extra information stored in "more info" tab of anime.</td></tr></table>  

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
// Send request for "Cowboy Bebop" anime
Anime cowboyBebop = jikan.GetAnime(1, AnimeExtension.Episodes).Result;

foreach (var cowboyBebop in bebop.EpisodeCollection)
{
	System.Console.WriteLine(episode.Title);
}
```

## Anime Object Properties

 <table><tr><th>Name</th><th>Description</th><th>Additional info</tr>
<tr><td>Aired</td><td>
Assiociative keys "from" and "to" which are alternative version of AiredString in ISO8601 format.
</td></tr><tr><td>AiredString</td><td>
Airing string parsed from anime's page.
</td></tr><tr><td>Airing</td><td>
Is anime currently airing.
</td></tr><tr><td>Background</td><td>
Anime's background info. Return null if don't have any.
</td></tr><tr><td>Broadcast</td><td>
Anime broadcast day and timings (usually JST).
</td></tr><tr><td>Characters</td><td>
Anime's characters collection with basic information.
</td><td>Requires "CharactersStaff" extension</td></tr><tr><td>Completed</td><td>
Number of users who labeled anime status as "completed"
</td><td>Requires "Stats" extension</td></tr><tr><td>Dropped</td><td>
Number of users who labeled anime status as "dropped"
</td><td>Requires "Stats" extension</td></tr><tr><td>Duration</td><td>
Anime's duration per episode.
</td></tr><tr><td>EndingTheme</td><td>
Anime's ending themes numerically indexed with array values.
</td></tr><tr><td>EpisodeCollection</td><td>
Anime's ending themes numerically indexed with array values.
</td><td>Requires "Episodes" extension</td></tr><tr><td>Episodes</td><td>
Anime's episode count.
</td></tr><tr><td>Favorites</td><td>
Anime favourite count on MyAnimeList.
</td></tr><tr><td>Genres</td><td>
Anime's genres numerically indexed with array values.
</td></tr><tr><td>Images</td><td>
Anime's extra image URLs.
</td><td>Requires "Pictures" extension</td></tr><tr><td>ImageURL</td><td>
Anime's main image URL.
</td></tr><tr><td>Licensors</td><td>
Anime's licensors numerically indexed with array values.
</td></tr><tr><td>LinkCanonical</td><td>
Anime's canonical link.
</td></tr><tr><td>MalId</td><td>
ID associated with MyAnimeList.
</td></tr><tr><td>Members</td><td>
Anime members count on MyAnimeList.
</td></tr><tr><td>MoreInfo</td><td>
Extra information stored in "more info" tab.
</td><td>Requires "MoreInfo" extension</td></tr><tr><td>News</td><td>
News related to anime.
</td><td>Requires "News" extension</td></tr><tr><td>OnHold</td><td>
Number of users who labeled anime status as "on hold"
</td><td>Requires "Stats" extension</td></tr><tr><td>OpeningTheme</td><td>
Anime's opening themes numerically indexed with array values.
</td></tr><tr><td>PlanToWatch</td><td>
Number of users who labeled anime status as "plan to watch"
</td><td>Requires "Stats" extension</td></tr><tr><td>Popularity</td><td>
Anime popularity rank on MyAnimeList.
</td></tr><tr><td>Premiered</td><td>
Season and year the anime premiered.
</td></tr><tr><td>Producers</td><td>
Anime's producers numerically indexed with array values.
</td></tr><tr><td>PromoVideos</td><td>
Anime's related videos URLs.
</td><td>Requires "Videos" extension</td></tr><tr><td>Rank/td><td>
Anime rank on MyAnimeList (score).
</td></tr><tr><td>Rating</td><td>
Anime's age rating.
</td></tr><tr><td>Related</td><td>
Anime's related items (anime, manga, spin offs, etc.)
</td></tr><tr><td>>Score</td><td>
Anime's score on MyAnimeList up to 2 decimal places.
</td></tr><tr><td>ScoredBy</td><td>
Number of people the anime has been scored by.
</td></tr><tr><td>ScoreStats</td><td>
Number of users who added anime to their lists.
</td><td>Requires "Stats" extension</td></tr><tr><td>Source</td><td>
Anime source (e .g. "Manga" or "Original").
</td></tr><tr><td>Staff</td><td>
Anime's staff collection with basic information.
</td><td>Requires "CharactersStaff" extension</td></tr><tr><td>Status</td><td>
Anime's status (e. g. "Airing").
</td></tr><tr><td>Studios</td><td>
Anime's studio(s) numerically indexed with array values.
</td></tr><tr><td>Synopsis</td><td>
Anime's synopsis.
</td></tr><tr><td>Title</td><td>
Title of the anime.
</td></tr><tr><td>TitleEnglish</td><td>
Title of the anime in English.
</td></tr><tr><td>TitleJapanese</td><td>
Title of the anime in Japanese.
</td></tr><tr><td>TitleSynonyms</td><td>
Anime's multiple titles (if any) seperated by a comma. Return null if there is none.
</td></tr><tr><td>Topics</td><td>
Forum topics related to anime.
</td><td>Requires "Forum" extension</td></tr><tr><td>Type</td><td>
Anime type (e. g. "TV", "Movie").
</td></tr><tr><td>Watching</td><td>
Number of users who labeled anime status as "watching"
</td><td>Requires "Stats" extension</td></tr></table> 