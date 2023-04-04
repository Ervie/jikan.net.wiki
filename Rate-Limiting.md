By default, Jikan v4 API supports following quota rule:
* Daily Limit: Unlimited
* 30 requests / minute
* 2 requests / second
* Cached request does not count towards count

In case of going overboard, you can expect http error code 429 (too many requests). Jikan.Net support rate limiting by default (versions 2.6.0 or newer), but you can configure your own rules.

This can be achieved via injecting `JikanClientConfiguration` with proper lists of `TaskLimiterConfiguration`. Each `TaskLimiterConfiguration` on the list defines a rule based on two arguments - max number of calls and timespan in which they can be made.

**Remember, that each Jikan instance can have it's own rate limiter configuration, which does not count towards global call made from your application.** 

### Examples

```
// Allow one request per second
var config = new JikanClientConfiguration()
{
    LimiterConfigurations = new List<TaskLimiterConfiguration>()
    {
        new(1, TimeSpan.FromMilliseconds(1000))
    }
};
var jikan = new Jikan(config);


// Allow one request per 3 seconds
var config = new JikanClientConfiguration()
{
    LimiterConfigurations = new List<TaskLimiterConfiguration>()
    {
        new(1, TimeSpan.FromMilliseconds(3000))
    }
};
jikan = new Jikan(config);



// Allow one request per 3 seconds, and 2 per 5 seconds
var config = new JikanClientConfiguration()
{
    LimiterConfigurations = new List<TaskLimiterConfiguration>()
    {
        new(1, TimeSpan.FromMilliseconds(3000)),
        new(2, TimeSpan.FromMilliseconds(5000))
    }
};
jikan = new Jikan(config);


// Allow one request per 500 miliseconds, and max 100 per minute
var config = new JikanClientConfiguration()
{
    LimiterConfigurations = new List<TaskLimiterConfiguration>()
    {
        new(1, TimeSpan.FromMilliseconds(500)),
        new(100, TimeSpan.FromMinutes(1))
    }
};
jikan = new Jikan(config);

``` 

### Predefined setups

There are also two predefined values, which can be accessed via static methods: `TaskLimiterConfiguration.None` and `TaskLimiterConfiguration.Default`

```
// Default rules
var config = new JikanClientConfiguration();
var jikan = new Jikan(config);

// Default rules (passed explicitly)
var config = new JikanClientConfiguration()
{
    LimiterConfigurations = TaskLimiterConfiguration.Default
};
var jikan = new Jikan(config);

// No rate limiting
var config = new JikanClientConfiguration()
{
    LimiterConfigurations = TaskLimiterConfiguration.None
};
jikan = new Jikan(config);
```

The default rules are as follows:

```
public static List<TaskLimiterConfiguration> Default { get; } = new()
{
    new TaskLimiterConfiguration(1, TimeSpan.FromMilliseconds(300)),    // Space every request by at least 300ms
    new TaskLimiterConfiguration(3, TimeSpan.FromMilliseconds(1000)),   // Rate limit for request bursts (3/s)
    new TaskLimiterConfiguration(4, TimeSpan.FromMilliseconds(4000))    // Baseline limit (60/min)
};
```