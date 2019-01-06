## `BaseJikanRequest`

Base model class for each Jikan request model, containing information about cache.
```csharp
public class JikanDotNet.BaseJikanRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | RequestCached | Is request cached. | 
| `Int32` | RequestCacheExpiry | Time till cache expiration (in seconds). | 
| `String` | RequestHash | Hash of the request. | 