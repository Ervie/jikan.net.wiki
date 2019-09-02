## GetSchedule

Returns current season schedule divided into separate days. This method parses item data by ID from ``https://myanimelist.net/anime/season/schedule``

### Parameters

#### GetSchedule()

No parameters. Return information about every weekday.

#### GetSchedule(`ScheduledDay` scheduledDay )

| Type | Name | Summary | 
| --- | --- | --- | 
| `ScheduledDay` | scheduledDay | Scheduled day to filter by. | 

### Selecting day of the week

If user does not pass the `scheduledDay` parameter, the method will return the schedule for all days of the week. To limit requested data, the user may use pass argument of <a href="https://github.com/Ervie/jikan.net/wiki/ScheduledDay">ScheduledDay</a> enum type. List of possible values:

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Unknown | Unknown schedule. | 
| `1` | Other | Irregular airing. | 
| `2` | Monday | Monday. | 
| `3` | Tuesday | Tuesday. | 
| `4` | Wednesday | Wednesday. | 
| `5` | Thursday | Thursday. | 
| `6` | Friday | Friday. | 
| `7` | Saturday | Saturday. | 
| `8` | Sunday | Sunday. | 
### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for schedule
Schedule schedule = await jikan.GetSchedule();

// Print title of each anime airing on monday
foreach (var mondayAnime in schedule.Monday)
{
	Console.WriteLine(mondayAnime.Title);
}

// Print title of each anime with irregular airing cycle.
foreach (var other in schedule.Other)
{
	Console.WriteLine(other.Title);
}

// Send request for Sunday schedule
schedule = await jikan.GetSchedule(ScheduledDay.Sunday);

// Print title of each anime airing on monday
foreach (var sundayAnime in schedule.Sunday)
{
	Console.WriteLine(sundayAnime.Title);
}

// Will throw Exception -> schedule.Monday is null!
foreach (var mondayAnime in schedule.Monday)
{
	Console.WriteLine(mondayAnime.Title);
}
```

## Schedule Properties

`GetSchedule` request return an <a href="https://github.com/Ervie/jikan.net/wiki/Schedule">Schedule</a> object. Schema:

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollection<AnimeSubEntry>` | Friday | All current season entries scheduled for Friday. | 
| `ICollection<AnimeSubEntry>` | Monday | All current season entries scheduled for Monday. | 
| `ICollection<AnimeSubEntry>` | Other | All current season entries scheduled for other days (irregular airing). | 
| `ICollection<AnimeSubEntry>` | Saturday | All current season entries scheduled for Saturday. | 
| `ICollection<AnimeSubEntry>` | Sunday | All current season entries scheduled for Sunday. | 
| `ICollection<AnimeSubEntry>` | Thursday | All current season entries scheduled for Thursday. | 
| `ICollection<AnimeSubEntry>` | Tuesday | All current season entries scheduled for Tuesday. | 
| `ICollection<AnimeSubEntry>` | Unknown | All current season entries scheduled for unknown airing. | 
| `ICollection<AnimeSubEntry>` | Wednesday | All current season entries scheduled for Wednesday. | 
 
Each of properties is a collection of `AnimeSubEntry`, which type for anime entry used in genres, schedules, seasons and producers requests. Check schema page for <a href="https://github.com/Ervie/jikan.net/wiki/AnimeSubEntry">more details</a>.