## GetAnimeReviewsAsync

Returns collection of anime reviews. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/{title}/reviews``.

### Parameters

#### GetAnimeReviewsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

#### GetAnimeReviewsAsync(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 
| `Int32` | page | Index of page folding 20 records of top ranging (e.g. 1 will return first 20 records, 2 will return record from 21 to 40 etc.) | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for revies of "Cowboy Bebop" anime
var bebopReviews = await jikan.GetAnimeReviewsAsync(1);

// Print reviewer username, overall score and helpful count of each review
foreach (var review in bebopReviews.Data)
{
	Console.WriteLine("Reviewer username: " + review.User.Username + ", overall score: " + review.ReviewScores.Overall + ",helpful count: " + review.Votes);
}

// Send request for revies of "Cowboy Bebop" anime, second page
bebopReviews = await jikan.GetAnimeReviewsAsync(1, 2);
```

## AnimeReviews Object Properties

`GetAnimeReviews` request returns a collection of <a href="https://github.com/Ervie/jikan.net/wiki/Review">Review</a> objects.