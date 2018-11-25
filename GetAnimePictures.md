## GetAnimePictures

Returns collections of links to pictures related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/pics``

### Parameters

#### GetAnimePictures(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Send request for episodes of "Cowboy Bebop" pictures
AnimePictures pictures = jikan.GetAnimePictures(1).Result;

// Print link to every picture.
foreach (Picture picture in pictures.Pictures)
{
	Console.WriteLine(picture.Large); ;
}
```

## AnimePictures Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<Picture>` | Pictures | Anime's extra image URLs. | 

Each Picture in collection contains link to small and large version. Picture class schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Large | Url to large version of the picture. | 
| `String` | Small | Url to small version of the picture. | 
