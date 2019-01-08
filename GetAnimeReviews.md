## GetAnimeRecommendations

Returns collection of anime reviews.. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/{title}/reviews``.

### Parameters

#### GetAnimeRecommendations(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 

#### GetAnimeRecommendations(`Int64` id, `Int32` page)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 
| `Int32` | page | Index of page folding 20 records of top ranging (e.g. 1 will return first 20 records, 2 will return record from 21 to 40 etc.) | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();

// Send request for revies of "Cowboy Bebop" anime
AnimeReviews bebopReviews = jikan.GetAnimeReviews(1).Result;

// Print reviewer username, overall score and helpful count of each review
foreach (var review in bebopReviews.Reviews)
{
	Console.WriteLine("Reviewer username: " + review.Reviewer.Username + ", overall score: " + review.Reviewer.Scores.Overall + ",helpful count: " + review.HelpfulCount);
}

// Send request for revies of "Cowboy Bebop" anime, second page
bebopReviews = jikan.GetAnimeReviews(1, 2).Result;
```

## AnimeReviews Object Properties

`GetAnimeReviews` request return an <a href="https://github.com/Ervie/jikan.net/wiki/AnimeReviews">AnimeReviews</a> object, which contains collection of `AnimeReview` object. Schema of the latter:

| Type | Name | Summary | 
| --- | --- | --- | 
| `AnimeReviewer` | Reviewer | Reviewer. | 
| `String` | Content | Review's content. | 
| `Nullable<DateTime>` | Date | Date of review creation. | 
| `Nullable<Int32>` | HelpfulCount | Number of times the review was marked as helpful. | 
| `Int64` | MalId | ID associated with MyAnimeList. | 
| `String` | URL | Review's URL. | 