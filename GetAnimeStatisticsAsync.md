## GetAnimeStatisticsAsync

Returns statistics related to anime with given MAL id. This method parses item data by ID from ``https://myanimelist.net/anime/{id}/stats``

### Parameters

#### GetAnimeStatisticsAsync(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of anime. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for episodes of "Cowboy Bebop" statistics
var stats = var jikan.GetAnimeStatisticsAsync(1);

// Print statistics to output.
Console.WriteLine("Comppleted by " + stats.Completed + " users");
Console.WriteLine("Being watched by " + stats.Watching + " users");
Console.WriteLine("Dropped by " + stats.Dropped + " users");
```

## AnimeStatistics Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Int32>` | Completed | Number of users who labeled anime status as "completed" | 
| `Nullable<Int32>` | Dropped | Number of users who labeled anime status as "dropped" | 
| `Nullable<Int32>` | OnHold | Number of users who labeled anime status as "on hold" | 
| `Nullable<Int32>` | PlanToWatch | Number of users who labeled anime status as "plan to watch" | 
| `ScoringStats` | ScoreStats | Number of users who added anime to their lists. | 
| `Nullable<Int32>` | Watching | Number of users who labeled anime status as "watching" | 

To check ScoreStats schema, go to <a href="ScoringStats">ScoringStats</a> class schema.