## GetStatusMetadata

Return Jikan REST API metadata - status.

### GetStatusMetadata

#### GetStatusMetadata()

No parameters required

### Usage

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);

// Send request for Jikan status metadata.
StatusMetadata statusMetadata = await jikan.GetStatusMetadata();

// Print amount of today's and weekly requests.
Console.WriteLine("Today requests:" + statusMetadata.RequestsToday + ", weekly: " + statusMetadata.RequestsThisWeek);
```

## StatusMetadata Object Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CachedRequests | Cached requests. | 
| `String` | ConnectedClients | Number of currently connected clients. | 
| `Int32` | RequestsThisMonth | Amount of requests this month. | 
| `Int32` | RequestsThisWeek | Amount of requests this week. | 
| `Int32` | RequestsToday | Amount of requests today. | 
| `String` | TotalConnectionsReceived | Total number of connections received. | 