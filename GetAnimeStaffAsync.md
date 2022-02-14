## GetAnimeStaffAsync

Returns collections of staff of an anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/characters``

### Parameters

#### GetAnimeStaffAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

### Usage

```csharp
// Send request for "Cowboy Bebop" staff
var staff = async jikan.GetAnimeStaffAsync(1);

// Print all staff members names and their position during production.
foreach (var staffMember in staff.Data)
{
	Console.WriteLine(staffMember.Person.Name + " (" + String.Join(", ", staffMember.Role) + ")");
}
```


## AnimeStaffPosition Object Properties

`GetAnimeStaffAsync` request return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/AnimeStaffPosition">AnimeStaffPosition</a> objects.
