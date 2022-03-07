## GetMangaPicturesAsync

Returns collections of links to pictures related to mangawith given MAL id. This method parses item data by ID from ``https://myanimelist.net/manga/{id}/pics``

### Parameters

#### GetMangaPicturesAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 


### Usage

```csharp
// Initialize JikanWrapper
var jikan = new Jikan();

// Send request for pictures of "Berserk" manga. 
var berserkPics = jikan.GetMangaPicturesAsync(2);

// Print link to every picture.
foreach (var picture in berserkPics)
{
	Console.WriteLine(picture.JPG.LargeImageUrl); ;
}
```

## MangaPictures Object Properties

This method return a collection of <a href="https://github.com/Ervie/jikan.net/wiki/Image">Image</a> objects.