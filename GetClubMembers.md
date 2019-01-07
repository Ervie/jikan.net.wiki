## GetClubMembers

Return club's member list. This method parses item data by ID from ``https://myanimelist.net/clubs.php?id={id}&&action=view&t=members``

### Parameters

#### GetClubMembers(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of the club. | 

#### GetClubMembers(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of the club. | 
| `Int32` | page | Index of page folding 36 records of top ranging (e.g. 1 will return first 36 records, 2 will return record from 37 to 72 etc.) | 

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for "Cowboy Bebop" club profile.
Club club = await jikan.GetClub(1);

// Output -> "Category: Anime"
Console.WriteLine("Category: " + club.Category);

// Output -> "Type: public"
Console.WriteLine("Type: " + club.Type);

// Print name of each staff member in this club
foreach (var staffMember in club.Staff)
{
	Console.WriteLine(staffMember.Name);
}

// Send request for "Cowboy Bebop" club members -> second page.
members = await jikan.GetClubMembers(1, 2);
```

## ClubMembers Object Properties

`GetClubMembers` request return an <a href="https://github.com/Ervie/jikan.net/wiki/ClubMembers">ClubMembers</a> object, which consist of `ClubMember` collection. Schema of the latter:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ImageURL | Club member's image URL | 
| `String` | URL | Club member's URL | 
| `String` | Username | Club member's Username. | 
