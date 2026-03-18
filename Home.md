<h2>Welcome to the jikan.net wiki!</h2>

<h3>Important - current documentation is for versions 1.x of library and is largely obsolete (although most of the endpoints overlaps). The newer version of documentation is now part of the repository under docs</h3>

[Link to docs](https://github.com/Ervie/jikan.net/tree/master/docs)

## Old (v1) documentation

<a href="Getting-Started">Getting started</a>

<a href="Using-own-instance-of-Jikan">Using own instance of Jikan</a>

<a href="Rate-Limiting">Rate Limiting</a>

<a href="Migrating-from-1.x-to-2.0">Migrating to version 2.0</a>
## Available methods

### Anime

- <a href="GetAnimeAsync">GetAnimeAsync</a>
- <a href="GetAnimeEpisodesAsync">GetAnimeEpisodesAsync</a>
- <a href="GetAnimeCharactersAsync">GetAnimeCharactersAsync</a>
- <a href="GetAnimeStaffAsync">GetAnimeStaffAsync</a>
- <a href="GetAnimeForumTopicsAsync">GetAnimeForumTopicsAsync</a>
- <a href="GetAnimeMoreInfoAsync">GetAnimeMoreInfoAsync</a>
- <a href="GetAnimeNewsAsync">GetAnimeNewsAsync</a>
- <a href="GetAnimePicturesAsync">GetAnimePicturesAsync</a>
- <a href="GetAnimeRecommendationsAsync">GetAnimeRecommendationsAsync</a>
- <a href="GetAnimeReviewsAsync">GetAnimeReviewsAsync</a>
- <a href="GetAnimeStatisticsAsync">GetAnimeStatisticsAsync</a>
- <a href="GetAnimeUserUpdatesAsync">GetAnimeUserUpdatesAsync</a>
- <a href="GetAnimeVideosAsync">GetAnimeVideosAsync</a>

### Characters

- <a href="GetCharacter">GetCharacter</a>
- <a href="GetCharacterPictures">GetCharacterPictures</a>

### Club

- <a href="GetClub">GetClub</a>
- <a href="GetClubMembers">GetClubMembers</a>

### Manga

- <a href="GetMangaAsync">GetMangaAsync</a>
- <a href="GetMangaCharactersAsync">GetMangaCharactersAsync</a>
- <a href="GetMangaForumTopicsAsync">GetMangaForumTopicsAsync</a>
- <a href="GetMangaMoreInfoAsync">GetMangaMoreInfoAsync</a>
- <a href="GetMangaNewsAsync">GetMangaNewsAsync</a>
- <a href="GetMangaPicturesAsync">GetMangaPicturesAsync</a>
- <a href="GetMangaRecommendationsAsync">GetMangaRecommendationsAsync</a>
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
var jikan = new Jikan();

// Send request for "Cowboy Bebop" anime
Anime cowboyBebop = await jikan.GetAnimeAsync(1);

// Output -> "Cowboy Bebop"
Console.WriteLine(cowboyBebop.Data.Title);
// Output -> "TV"
Console.WriteLine(cowboyBebop.Data.Type);
// Output -> "R - 17+ (violence & profanity)"
Console.WriteLine(cowboyBebop.Data.Rating);


// Send request for "Berserk" manga
var berserkManga = await jikan.GetMangaAsync(2);

// Output -> "Berserk"
Console.WriteLine(berserkManga.Data.Title);
// Output -> "Publishing"
Console.WriteLine(berserkManga.Data.Status);


// Send request for Hayao Miyazaki
var hayaoMiyazaki = awiat jikan.GetPersonAsync(1870);

// Output -> "宮崎"
Console.WriteLine(hayaoMiyazaki.Data.FamilyName);


// Send request for Lain Iwakura
var lainIwakura = await jikan.GetCharacterAsync(2219);


// Output -> "https://myanimelist.net/character/2219/Lain_Iwakura"
Console.WriteLine(lainIwakura.Data.Url);

var lainVA = await jikan.GetCharacterAnimeAsync(2219);

// List Lain's voice actresses with their respective languages
foreach (var entry in lainVA)
{
    Console.WriteLine("Name: " + entry.Person.Name + ", language: " + entry.Language);
}

var lainAnime = await jikan.GetCharacterAnimeAsync(2219);

// List all anime in which Lain appeared
foreach (var entry in lainAnime)
{
    Console.WriteLine("Title: " + entry.Anime.Title);
}
```
