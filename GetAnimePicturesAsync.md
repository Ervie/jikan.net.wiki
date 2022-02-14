## GetAnimePicturesAsync

Returns collections of links to pictures related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/pics``

### Parameters

#### GetAnimePicturesAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Send request for episodes of "Cowboy Bebop" pictures
var pictures = await jikan.GetAnimePicturesAsync(1);

// Print link to every picture (jpg format).
foreach (var picture in pictures.Data)
{
	Console.WriteLine(picture.JPG.ImageUrl); ;
}
```

## Image Object Properties

This method return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/Image">Image</a> objects.