Welcome to the jikan.net wiki!

<a href="Getting-Started">Getting started</a>

<a href="Using-own-instance-of-Jikan">Using own instance of Jikan</a>

<a href="Issue-with-Winforms">Winforms issue</a>
## Available methods

### Anime

- <a href="GetAnime">GetAnime</a>
- <a href="GetAnimeEpisodes">GetAnimeEpisodes</a>
- <a href="GetAnimeCharactersStaff">GetAnimeCharactersStaff</a>
- <a href="GetAnimeForumTopics">GetAnimeForumTopics</a>
- <a href="GetAnimeMoreInfo">GetAnimeMoreInfo</a>
- <a href="GetAnimeNews">GetAnimeNews</a>
- <a href="GetAnimePictures">GetAnimePictures</a>
- <a href="GetAnimeRecommendations">GetAnimeRecommendations</a>
- <a href="GetAnimeReviews">GetAnimeReviews</a>
- <a href="GetAnimeStatistics">GetAnimeStatistics</a>
- <a href="GetAnimeUserUpdates">GetAnimeUserUpdates</a>
- <a href="GetAnimeVideos">GetAnimeVideos</a>

### Characters

- <a href="GetCharacter">GetCharacter</a>
- <a href="GetCharacterPictures">GetCharacterPictures</a>

### Club

- <a href="GetClub">GetClub</a>
- <a href="GetClubMembers">GetClubMembers</a>

### Manga

- <a href="GetManga">GetManga</a>
- <a href="GetMangaCharacters">GetMangaCharacters</a>
- <a href="GetMangaForumTopics">GetMangaForumTopics</a>
- <a href="GetMangaMoreInfo">GetMangaMoreInfo</a>
- <a href="GetMangaNews">GetMangaNews</a>
- <a href="GetMangaPictures">GetMangaPictures</a>
- <a href="GetMangaRecommendations">GetMangaRecommendations</a>
- <a href="GetMangaReviews">GetMangaReviews</a>
- <a href="GetMangaStatistics">GetMangaStatistics</a>
- <a href="GetMangaUserUpdates">GetMangaUserUpdates</a>

### People

- <a href="GetPerson">GetPerson</a>
- <a href="GetPersonPictures">GetPersonPictures</a>

### Rankings

- <a href="GetAnimeTop">GetAnimeTop</a>
- <a href="GetCharactersTop">GetCharactersTop</a>
- <a href="GetMangaTop">GetMangaTop</a>
- <a href="GetPeopleTop">GetPeopleTop</a>

### Season

- <a href="GetSeason">GetSeason</a>
- <a href="GetSeasonArchive">GetSeasonArchive</a>
- <a href="GetSeasonLater">GetSeasonLater</a>

### Search

- <a href="SearchAnime">SearchAnime</a>
- <a href="SearchCharacter">SearchCharacter</a>
- <a href="SearchManga">SearchManga</a>
- <a href="SearchPerson">SearchPerson</a>

### Users

- <a href="GetUserAnimeList">GetUserAnimeList</a>
- <a href="GetUserFriends">GetUserFriends</a>
- <a href="GetUserHistory">GetUserHistory</a>
- <a href="GetUserMangaList">GetUserMangaList</a>
- <a href="GetUserProfile">GetUserProfile</a>

### Other

- <a href="GetAnimeGenre">GetAnimeGenre</a>
- <a href="GetMagazine">GetMagazine</a>
- <a href="GetMangaGenre">GetMangaGenre</a>
- <a href="GetProducer">GetProducer</a>
- <a href="GetSchedule">GetSchedule</a>

### Jikan Metadata 

- <a href="StatusMetadata">StatusMetadata</a>

## Quick Start

## C#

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


// Send request for "Berserk" manga
Manga berserkManga = jikan.GetManga(2).Result;

// Output -> "Berserk"
Console.WriteLine(berserkManga.Title);
// Output -> "Publishing"
Console.WriteLine(berserkManga.Status);


// Send request for Hayao Miyazaki
Person hayaoMiyazaki = jikan.GetPerson(1870).Result;

// List Miyazaki anime on output
foreach (var staffPosition in hayaoMiyazaki.AnimeStaffPositions)
{
    Console.WriteLine("Anime: " + staffPosition.Anime.Name + ", role: " + staffPosition.Role);
}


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

## VB.NET

```vbnet
Dim jikan As Jikan

' Initialize JikanWrapper
jikan = New Jikan(True)

' Send request for "Cowboy Bebop" anime
Dim cowboyBebop = jikan.GetAnime(1).Result

' Output -> "Cowboy Bebop"
Console.WriteLine(cowboyBebop.Title)
' Output -> "TV"
Console.WriteLine(cowboyBebop.Type)
'Output -> "R - 17+ (violence & profanity)"
Console.WriteLine(cowboyBebop.Rating)


' Send request for "Berserk" manga
Dim berserkManga = jikan.GetManga(2).Result

' Output -> "Berserk"
Console.WriteLine(berserkManga.Title)
' Output -> "Publishing"
Console.WriteLine(berserkManga.Status)

' Send request for Hayao Miyazaki
Dim hayaoMiyazaki = jikan.GetPerson(1870).Result

' List Miyazaki anime on output
For Each staffPosition In hayaoMiyazaki.AnimeStaffPositions
    Console.WriteLine("Anime: " + staffPosition.Anime.Name + ", role: " + staffPosition.Role)
Next


' Send request for Lain Iwakura
Dim lainIwakura = jikan.GetCharacter(2219).Result

' List Lain's voice actresses with their respective languages
For Each voiceActor In lainIwakura.VoiceActors
    Console.WriteLine("Name: " + voiceActor.Name + ", language: " + voiceActor.Language)
Next

' List all anime in which Lain appeared
For Each anime In lainIwakura.Animeography
    Console.WriteLine("Title: " + anime.Name)
Next
```