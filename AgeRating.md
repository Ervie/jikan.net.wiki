## `AgeRating`

Age rating for anime or manga (search config).
```csharp
public enum JikanDotNet.AgeRating
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | EveryRating | Allow each rating. | 
| `1` | G | All ages. | 
| `2` | PG| Parental Guidance (Children). | 
| `4` | PG13 | Teens 13 or older. | 
| `5` | R17 | Rated 17 and above (Violence and Profanity). | 
| `6` | R | Mild nudity. | 
| `7` | RX | Adult (Hentai). | 