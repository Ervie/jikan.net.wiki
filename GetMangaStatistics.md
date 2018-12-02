## GetMangaStatistics

Returns statistics related to mangawith given MAL id. This method parses item data by ID from ``https://myanimelist.net/mangawith /{id}/stats``

### Parameters

#### GetMangaStatistics(`Int64` id)

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | id | MAL id of manga. | 


### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for statistics of "Berserk" manga 
MangaStats berserkStats = jikan.GetMangaStatistics(2).Result;

// Print statistics to output.
Console.WriteLine("Completed by " + berserkStats.Completed + " users");
Console.WriteLine("Being read by " + berserkStats.Reading + " users");
Console.WriteLine("Dropped by " + berserkStats.Dropped + " users");
```

## MangaStats Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Int32>` | Completed | Number of users who labeled manga status as "completed" | 
| `Nullable<Int32>` | Dropped | Number of users who labeled manga status as "dropped" | 
| `Nullable<Int32>` | OnHold | Number of users who labeled manga status as "on hold" | 
| `Nullable<Int32>` | PlanToRead| Number of users who labeled manga status as "plan to read" | 
| `ScoringStats` | ScoreStats | Number of users who added manga to their lists. | 
| `Nullable<Int32>` | Reading| Number of users who labeled manga status as "reading" | 

To check ScoreStats schema, go to <a href="ScoringStats">ScoringStats</a> class schema.