## GetMangaPictures

Returns collections of links to pictures related to mangawith given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/pics``

### Parameters

#### GetMangaPictures(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for pictures of "Berserk" manga. 
MangaPictures berserkPics = jikan.GetMangaPictures(2).Result;

// Print link to every picture.
foreach (Picture picture in pictures.Pictures)
{
	Console.WriteLine(picture.Large); ;
}
```

## MangaPictures Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<Picture>` | Pictures | Mangaextra image URLs. | 

Each Picture in collection contains link to small and large version. Picture class schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Large | Url to large version of the picture. | 
| `String` | Small | Url to small version of the picture. | 
