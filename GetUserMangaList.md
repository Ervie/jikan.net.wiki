## GetUserMangaList

Returns entries on user's manga list. This method parses item data by username from ``https://myanimelist.net/mangalist/{username}``. Returned list is paged with page size equal 300 manga entries.

### Parameters

#### GetUserMangaList(`String` username)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | username | Username. | 

#### GetUserMangaList(`String` username, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | username | Username. | 
| `Int32` | page | Index of page folding 300 records of top ranging (e.g. 1 will return first 300 records, 2 will return record from 301 to 600 etc.) | 

#### GetUserMangaList(`String` username, `UserMangaListExtension` filter)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | username | Username. | 
| `UserMangaListExtension` | filter | Option to filter list. | 

#### GetUserMangaList(`String` username, `Int32` page, `UserMangaListExtension` filter)

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | username | Username. | 
| `Int32` | page | Index of page folding 300 records of top ranging (e.g. 1 will return first 300 records, 2 will return record from 301 to 600 etc.) | 
| `UserMangaListExtension` | filter | Option to filter list. | 

### Filtering

By default `GetUserMangaList` returns information about all manga entries. It is possible to filter returned entries using overload method with `UserMangaListExtension` enum. List of possible values:


| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | All | Basic extension, parse data for all entries. | 
| `1` | Reading | Reading extension, parses only manga with reading status. | 
| `2` | Completed | Completed extension, parses only manga with completed status. | 
| `3` | OnHold | On hold extension, parses only manga with on hold status. | 
| `4` | Dropped | Dropped extension, parses only manga with dropped status. | 
| `5` | PlanToRead | Plan to read extension, parses only manga with plan to read status. | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for manga list of user with "SonMati" username (first 300 entries)
UserMangaList mangalist = await jikan.GetUserMangaList("SonMati");

// Print first 300 manga on requested list wiht scores assigned by user.
foreach (var manga in mangalist.Manga)
{
	Console.WriteLine("Title: " + manga.Title + ", " + manga.Score);
}

// Send request for manga list of user with "SonMati" username (entries from position 301 to 600).
mangalist = await jikan.GetUserMangaList("SonMati", 2);

// Send request for manga list of user with "SonMati" username (reading manga only).
mangalist = await jikan.GetUserMangaList("SonMati", UserMangaListExtension.Reading);

// Send request for manga list of user with "SonMati" username (completed manga only, from position 301 to 600).
mangalist = await jikan.GetUserMangaList("SonMati", UserMangaListExtension.Completed, 2);
```

## UserMangaList Properties

`GetUserMangaList` request return an <a href="https://github.com/Ervie/jikan.net/wiki/UserMangaList">UserMangaList</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<MangaListEntry>` | Manga | Collection of user's manga on their manga list. | 

`Manga` is a collection of `MangaListEntry` objects. For schema for latter, check <a href="https://github.com/Ervie/jikan.net/wiki/MangaListEntry">it's page</a>.