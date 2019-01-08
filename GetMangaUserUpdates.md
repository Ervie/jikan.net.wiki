## GetMangaUserUpdates

Returns collection of manga user updates. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/{title}/stats``

### Parameters

#### GetMangaUserUpdates(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 

#### GetMangaUserUpdates(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 
| `Int32` | page | Index of page folding 75 records (e.g. 1 will return first 75 records, 2 will return record from 76 to 150 etc.) | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for user updates of "Berserk" manga
MangaUserUpdates berserkUpdates = await jikan.GetMangaUserUpdates(2);

// Print username and number of read chapters for each update
foreach (var update in berserkUpdates.Updates)
{
	Console.WriteLine("User " + update.Username + " read " + update.ChaptersRead + " of " + update.ChaptersTotal + " chapters.");
}

// Send request for user updates of "Berserk" manga, second page
berserkUpdates = await jikan.GetMangaUserUpdates(2, 2);
```

## MangaUserUpdates Object Properties

`GetMangaUserUpdates` request return an <a href="https://github.com/Ervie/jikan.net/wiki/MangaUserUpdates">MangaUserUpdates</a> object, which contains collection of `MangaUserUpdate` object. Schema of the latter:

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<DateTime>` | Date | Date ofd the update. | `Nullable<Int32>` | ChaptersRead | Amount of chapters read by the user. | 
| `Nullable<Int32>` | ChaptersTotal | Total amount of the chapters. | | 
| `String` | ImageURL | User's image URL | 
| `Nullable<Int32>` | Score | User's score. | 
| `String` | Status | Status (reading, watching, completed, etc.) | 
| `String` | URL | User's URL | 
| `String` | Username | Username. | 
| `Nullable<Int32>` | VolumesRead | Amount of volumes read by the user. | 
| `Nullable<Int32>` | VolumesTotal | Total amount of the volumes. | 