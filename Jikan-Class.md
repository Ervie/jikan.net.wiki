<document xmlns:msxsl="urn:schemas-microsoft-com:xslt" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:xlink="http://www.w3.org/1999/xlink">
<file name="8c77f2fc-98e9-eb08-9730-b9692676b479" />

# Jikan Class<span id="PageHeader"> </span>
 

**Namespace:** <a href="ad62b442-2265-c407-7fac-bbc2e4667d86">JikanDotNet</a><br />**Assembly:** JikanDotNet (in JikanDotNet.dll) Version: 1.1.0

## Constructor Syntax

**C#**<br />
``` C#
public Jikan(
	bool useHttps,
	bool surpressException = true
)
```

#### Parameters

 <dl><dt>useHttps</dt>
<dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System<span class="languageSpecificText"><span class="cs">.</span><span class="vb">.</span><span class="cpp">::</span><span class="nu">.</span><span class="fs">.</span></span>Boolean</a><br />Should client send SSL encrypted requests.</dd>
<dt>surpressException (Optional)</dt>
<dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System<span class="languageSpecificText"><span class="cs">.</span><span class="vb">.</span><span class="cpp">::</span><span class="nu">.</span><span class="fs">.</span></span>Boolean</a><br />Should exception be thrown in case of failed request. If true, failed request return null.</dd>
</dl> 

The <a href="96a3cb75-b1a5-590f-eae3-de9d5a40f67b">Jikan</a> type exposes the following members.

## Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Endpoint | End to which request will be send to. | 


## Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<Anime>` | GetAnime(`Int64` id) | Return anime with given MAL id. | 
| `Task<AnimeCharactersStaff>` | GetAnimeCharactersStaff(`Int64` id) | Return collections of characters and staff of anime with given MAL id. | 
| `Task<AnimeEpisodes>` | GetAnimeEpisodes(`Int64` id, `Int32` page) | Return list of episodes for anime with given MAL id. | 
| `Task<AnimeEpisodes>` | GetAnimeEpisodes(`Int64` id) | Return list of episodes for anime with given MAL id. | 
| `Task<ForumTopics>` | GetAnimeForumTopics(`Int64` id) | Return collections of forum topics related to anime with given MAL id. | 
| `Task<AnimeGenre>` | GetAnimeGenre(`Int64` genreId) | Return information about anime genre. | 
| `Task<AnimeGenre>` | GetAnimeGenre(`GenreSearch` genre) | Return information about anime genre. | 
| `Task<AnimeGenre>` | GetAnimeGenre(`Int64` genreId, `Int32` page) | Return information about anime genre. | 
| `Task<AnimeGenre>` | GetAnimeGenre(`GenreSearch` genre, `Int32` page) | Return information about anime genre. | 
| `Task<MoreInfo>` | GetAnimeMoreInfo(`Int64` id) | Return additional information related to anime with given MAL id. | 
| `Task<AnimeNews>` | GetAnimeNews(`Int64` id) | Return collections of news related to anime with given MAL id. | 
| `Task<AnimePictures>` | GetAnimePictures(`Int64` id) | Return collections of links to pictures related to anime with given MAL id. | 
| `Task<AnimeStats>` | GetAnimeStatistics(`Int64` id) | Return statistics related to anime with given MAL id. | 
| `Task<AnimeTop>` | GetAnimeTop() | Return list of top anime. | 
| `Task<AnimeTop>` | GetAnimeTop(`Int32` page) | Return list of top anime. | 
| `Task<AnimeTop>` | GetAnimeTop(`TopAnimeExtension` extension) | Return list of top anime. | 
| `Task<AnimeTop>` | GetAnimeTop(`Int32` page, `TopAnimeExtension` extension = None) | Return list of top anime. | 
| `Task<AnimeVideos>` | GetAnimeVideos(`Int64` id) | Return collections of videos related to anime with given MAL id. | 
| `Task<Character>` | GetCharacter(`Int64` id) | Return character with given MAL id. | 
| `Task<CharacterPictures>` | GetCharacterPictures(`Int64` id) | Return collections of links to pictures related to character with given MAL id. | 
| `Task<CharactersTop>` | GetCharactersTop() | Return list of most popular characters. | 
| `Task<CharactersTop>` | GetCharactersTop(`Int32` page) | Return list of most popular characters. | 
| `Task<Magazine>` | GetMagazine(`Int64` id) | Returns information about magazine with given MAL id. | 
| `Task<Magazine>` | GetMagazine(`Int64` id, `Int32` page) | Returns information about magazine with given MAL id. | 
| `Task<Manga>` | GetManga(`Int64` id) | Return manga with given MAL id. | 
| `Task<MangaCharacters>` | GetMangaCharacters(`Int64` id) | Return collections of characters appearing in manga with given MAL id. | 
| `Task<ForumTopics>` | GetMangaForumTopics(`Int64` id) | Return collections of forum topics related to manga with given MAL id. | 
| `Task<MangaGenre>` | GetMangaGenre(`Int64` genreId) | Return information about manga genre. | 
| `Task<MangaGenre>` | GetMangaGenre(`GenreSearch` genre) | Return information about manga genre. | 
| `Task<MangaGenre>` | GetMangaGenre(`Int64` genreId, `Int32` page) | Return information about manga genre. | 
| `Task<MangaGenre>` | GetMangaGenre(`GenreSearch` genre, `Int32` page) | Return information about manga genre. | 
| `Task<MoreInfo>` | GetMangaMoreInfo(`Int64` id) | Return additional information related to manga with given MAL id. | 
| `Task<MangaNews>` | GetMangaNews(`Int64` id) | Return collections of news related to manga with given MAL id. | 
| `Task<MangaPictures>` | GetMangaPictures(`Int64` id) | Return collections of links to pictures related to manga with given MAL id. | 
| `Task<MangaStats>` | GetMangaStatistics(`Int64` id) | Return statistics related to manga with given MAL id. | 
| `Task<MangaTop>` | GetMangaTop() | Return list of top manga. | 
| `Task<MangaTop>` | GetMangaTop(`Int32` page) | Return list of top manga. | 
| `Task<MangaTop>` | GetMangaTop(`TopMangaExtension` extension) | Return list of top manga. | 
| `Task<MangaTop>` | GetMangaTop(`Int32` page, `TopMangaExtension` extension = None) | Return list of top manga. | 
| `Task<PeopleTop>` | GetPeopleTop() | Return list of most popular people. | 
| `Task<PeopleTop>` | GetPeopleTop(`Int32` page) | Return list of most popular people. | 
| `Task<Person>` | GetPerson(`Int64` id) | Return person with given MAL id. | 
| `Task<PersonPictures>` | GetPersonPictures(`Int64` id) | Return collections of links to pictures related to person with given MAL id. | 
| `Task<Producer>` | GetProducer(`Int64` id) | Returns information about producer with given MAL id. | 
| `Task<Producer>` | GetProducer(`Int64` id, `Int32` page) | Returns information about producer with given MAL id. | 
| `Task<Schedule>` | GetSchedule() | Return current season schedule. | 
| `Task<Schedule>` | GetSchedule(`ScheduledDay` scheduledDay) | Return current season schedule. | 
| `Task<Season>` | GetSeason() | Return current season preview. | 
| `Task<Season>` | GetSeason(`Int32` year, `Seasons` season) | Return current season preview. | 
| `Task<SeasonArchives>` | GetSeasonArchive() | Return list of availaible season to query with `JikanDotNet.Jikan.GetSeason(System.Int32,JikanDotNet.Seasons)` | 
| `Task<StatusMetadata>` | GetStatusMetadata() | Return Jikan REST API metadata - status. | 
| `Task<UserAnimeList>` | GetUserAnimeList(`String` username) | Returns entries on user's anime list. | 
| `Task<UserAnimeList>` | GetUserAnimeList(`String` username, `Int32` page) | Returns entries on user's anime list. | 
| `Task<UserAnimeList>` | GetUserAnimeList(`String` username, `UserAnimeListExtension` filter) | Returns entries on user's anime list. | 
| `Task<UserAnimeList>` | GetUserAnimeList(`String` username, `UserAnimeListExtension` filter, `Int32` page) | Returns entries on user's anime list. | 
| `Task<UserFriends>` | GetUserFriends(`String` username) | Returns information about user's friends with given username. | 
| `Task<UserFriends>` | GetUserFriends(`String` username, `Int32` page) | Returns information about user's friends with given username. | 
| `Task<UserHistory>` | GetUserHistory(`String` username) | Returns information about user's history with given username. | 
| `Task<UserHistory>` | GetUserHistory(`String` username, `UserHistoryExtension` historyExtension) | Returns information about user's history with given username. | 
| `Task<UserMangaList>` | GetUserMangaList(`String` username) | Returns entries on user's manga list. | 
| `Task<UserMangaList>` | GetUserMangaList(`String` username, `Int32` page) | Returns entries on user's manga list. | 
| `Task<UserMangaList>` | GetUserMangaList(`String` username, `UserMangaListExtension` filter) | Returns entries on user's manga list. | 
| `Task<UserMangaList>` | GetUserMangaList(`String` username, `UserMangaListExtension` filter, `Int32` page) | Returns entries on user's manga list. | 
| `Task<UserProfile>` | GetUserProfile(`String` username) | Returns information about user's profile with given username. | 
| `Task<AnimeSearchResult>` | SearchAnime(`String` query) | Return list of results related to search. | 
| `Task<AnimeSearchResult>` | SearchAnime(`String` query, `Int32` page) | Return list of results related to search. | 
| `Task<AnimeSearchResult>` | SearchAnime(`String` query, `AnimeSearchConfig` searchConfig) | Return list of results related to search. | 
| `Task<AnimeSearchResult>` | SearchAnime(`String` query, `Int32` page, `AnimeSearchConfig` searchConfig) | Return list of results related to search. | 
| `Task<CharacterSearchResult>` | SearchCharacter(`String` query) | Return list of results related to search. | 
| `Task<CharacterSearchResult>` | SearchCharacter(`String` query, `Int32` page) | Return list of results related to search. | 
| `Task<MangaSearchResult>` | SearchManga(`String` query) | Return list of results related to search. | 
| `Task<MangaSearchResult>` | SearchManga(`String` query, `Int32` page) | Return list of results related to search. | 
| `Task<MangaSearchResult>` | SearchManga(`String` query, `MangaSearchConfig` searchConfig) | Return list of results related to search. | 
| `Task<MangaSearchResult>` | SearchManga(`String` query, `Int32` page, `MangaSearchConfig` searchConfig) | Return list of results related to search. | 
| `Task<PersonSearchResult>` | SearchPerson(`String` query) | Return list of results related to search. | 
| `Task<PersonSearchResult>` | SearchPerson(`String` query, `Int32` page) | Return list of results related to search. | 
