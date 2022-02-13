Because Jikan update from v3 to v4 introduce some breaking changes to api structure, those changes had to be reflected in the wrapper. Updating directly from Jikan.net in versions 1.x to 2.0 will most likely result in some errors in your IDE. Below is are listed some tips how to switch painlessly

## Initialization

For better elasticity, there are only two constructor - parameterless (for quick jumping in) and with JikanClientConfiguration which contain all the additional. configuration parameters

| Was (v3) | Is (v4) | 
| --- | --- | 
| `Jikan()` | `Jikan()` |
| `Jikan("<url_to_your_instance>")` | `Jikan(new JikanClientConfiguration { Endpoint = "<url_to_your_instance>" })` |
| `Jikan(true, true)` | `Jikan(Jikan(new JikanClientConfiguration { SuppressException = true })` | 
| `Jikan("<url_to_your_instance>", true)` | `Jikan(new JikanClientConfiguration { Endpoint = "<url_to_your_instance>", SuppressException = true })` |

## Retrieving data

All response models now contains `Data` property where actual response data resides. Previously the data. was available at the top level, in the `Results` property or sometimes in other property - right now it has been standardized.
Some endpoints that allows paging also contain data about pagination (number of pages)

```csharp
_jikan = new Jikan();
// Send request for "Cowboy Bebop" anime
var bebopAnime = await _jikan.GetAnimeAsync(1);
// Output -> "Cowboy Bebop"
System.Console.WriteLine(bebopAnime.Data.Title);

```

## Available methods

The most important change is that all methods now contains `Async` suffix (as asynchronous methods should be). Some endpoints has been split into multiple, like to get related entries for anime one has to call `GetAnimeRelationsAsync` instead.

| Was (v3) | Is (v4) | 
| --- | --- | 
| `GetAnime` | `GetAnimeAsync`, `GetAnimeRelationsAsync` (for related entries) |
| `GetAnimeEpisodes` | `GetAnimeEpisodesAsync` (general), `GetAnimeEpisodeAsync` (for details) |
| `GetAnimeCharactersStaff` | `GetAnimeCharactersAsync`, `GetAnimeStaffAsync` |
| `GetAnimePictures` | `GetAnimePicturesAsync` |
| `GetAnimeNews` | `GetAnimeNewsAsync` |
| `GetAnimeVideos` | `GetAnimeVideosAsync` |
| `GetAnimeStatistics` | `GetAnimeStatisticsAsync` |
| `GetAnimeForumTopics` | `GetAnimeForumTopicsAsync` |
| `GetAnimeMoreInfo` | `GetAnimeMoreInfoAsync` |
| `GetAnimeRecommendations` | `GetAnimeRecommendationsAsync` |
| `GetAnimeReviews` | `GetAnimeReviewsAsync` |
| `GetAnimeUserUpdates` | `GetAnimeUserUpdatesAsync` |
| `GetManga` | `GetMangaAsync`, `GetMangaRelationsAsync` (for related entries) |
| `GetMangaPictures` | `GetMangaPicturesAsync` |
| `GetMangaCharacters` | `GetMangaCharactersAsync` |
| `GetMangaNews` | `GetMangaNewsAsync` |
| `GetMangaStatistics` | `GetMangaStatisticsAsync` |
| `GetMangaForumTopics` | `GetMangaForumTopicsAsync` |
| `GetMangaMoreInfo` | `GetMangaMoreInfoAsync` |
| `GetMangaRecommendations` | `GetMangaRecommendationsAsync` |
| `GetMangaReviews` | `GetMangaReviewsAsync` |
| `GetMangaUserUpdates` | `GetMangaUserUpdatesAsync` |
| `GetCharacter ` | `GetCharacterAsync`, `GetCharacterAnimeAsync`, `GetCharacterMangaAsync`, `GetCharacterVoiceActorsAsync` |
| `GetCharacterPictures ` | `GetCharacterPicturesAsync` |
| `GetPerson ` | `GetPersonAsync`, `GetPersonAnimeAsync`, `GetPersonMangaAsync`, `GetPersonVoiceActingRolesAsync` |
| `GetPersonPictures ` | `GetPersonPicturesAsync` |
| `GetSeason ` | `GetSeasonAsync` |
| `GetSeasonArchive ` | `GetSeasonArchiveAsync` |
| `GetSeasonLater ` | `GetUpcomingSeasonAsync` |
| `GetSchedule ` | `GetScheduleAsync` |
| `GetAnimeTop ` | `GetTopAnimeAsync` |
| `GetMangaTop ` | `GetTopMangaAsync` |
| `GetPeopleTop ` | `GetTopPeopleAsync` |
| `GetCharactersTop ` | `GetTopCharactersAsync` |
| `GetAnimeGenre ` | `GetAnimeGenresAsync` |
| `GetMangaGenre ` | `GetMangaGenresAsync` |
| `GetProducer ` | `GetProducersAsync` |
| `GetMagazine ` | `GetMagazinesAsync` |
| `GetUserProfile ` | `GetUserProfileAsync`, `GetUserStatisticsAsync`, `GetUserFavoritesAsync`, `GetUserAboutAsync` |
| `GetUserHistory ` | `GetUserHistoryAsync` |
| `GetUserFriends ` | `GetUserFriendsAsync` |
| `GetUserAnimeList ` | `GetUserAnimeListAsync` |
| `GetUserMangaList ` | `GetUserMangaListAsync` |
| `GetClub ` | `GetClubAsync`, `GetClubStaffAsync`, `GetClubRelationsAsync` |
| `GetClubMembers ` | `GetClubMembersAsync` |
| `SearchAnime ` | `SearchAnimeAsync` |
| `SearchManga ` | `SearchMangaAsync` |
| `SearchPerson ` | `SearchPersonAsync` |
| `SearchCharacter ` | `SearchCharacterAsync` |
| `GetStatusMetadata ` | `GetAnimeAsync` |

Removed methods

| Method | Comment | 
| --- | --- | 
| `GetStatusMetadata ` | Discontinued |

New methods

| Method | Comment | 
| --- | --- | 
| `GetAnimeThemesAsync` | Contain information about anime endings and openings. |
| `GetAnimeExternalLinksAsync` | Returns collection of external services links related to anime. |
| `GetMangaExternalLinksAsync` | Returns collection of external services links related to manga. |
| `GetTopReviewsAsync` | Returns list of most popular reviews. |
| `GetUserReviewsAsync` | Returns user's reviews. |
| `GetUserRecommendationsAsync` | Returns user's recommendations. |
| `GetUserClubsAsync` | Returns user's clubs. |
| `GetRandomAnimeAsync` | Gets random anime. |
| `GetRandomMangaAsync` | Gets random manga. |
| `GetRandomCharacterAsync` | Gets random character. |
| `GetRandomPersonAsync` | Gets random person. |
| `GetRandomUserAsync` | Gets random user. |
| `GetRecentAnimeRecommendationsAsync` | Gets collection of recently added anime recommendations. |
| `GetRecentMangaRecommendationsAsync` | Gets collection of recently added manga recommendations. |
| `GetRecentAnimeReviewsAsync` | Gets collection of recently added anime reviews. |
| `GetRecentMangaReviewsAsync` | Gets collection of recently added manga reviews. |
| `GetWatchRecentEpisodesAsync` | Return collection of recently released episodes details. |
| `GetWatchPopularEpisodesAsync` | Return collection of popular episodes details. |
| `GetWatchRecentPromosAsync` | Return collection of recently released promos details. |
| `GetWatchPopularPromosAsync` | Return collection of popular promos details. |
| `SearchUserAsync` | Gets random user. |
| `SearchClubAsync` | Gets random user. |