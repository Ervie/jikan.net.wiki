## GetPersonPictures

Returns collections of links to pictures related to person with given MAL id. This method parses item data by ID from ``https://myanimelist.net/people/{id}/pics``

### Parameters

#### GetPersonPictures(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of the person. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for pictures of Hayao Miyazaki.
PersonPictures hayaoMiyazakiPics = jikan.GetPersonPictures(1870).Result;

// Print link to every picture.
foreach (Picture picture in hayaoMiyazakiPics.Pictures)
{
	Console.WriteLine(picture.Large); ;
}

```

## PersonPicturesObject Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<Picture>` | Pictures | Person's extra image URLs. | 

Each Picture in collection contains link to small and large version. Picture class schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Large | Url to large version of the picture. | 
| `String` | Small | Url to small version of the picture. | 
