By default, jikan.net library sends requests to the default endpoint (As for 7th April 2019, default endpoint is set to `https://api.jikan.moe/v3/`). You may however host your own instance of Jikan REST API as described in an official [repository](https://github.com/jikan-me/jikan-rest#requirements). The benefits of hosting your own instance is lesser workload - in contrast to shared endpoint, you control who sends requests to Jikan.

To use jikan.net with your own instance, pass the url address as a string or Uri class to main class constructor.

```csharp
IJikan jikanClient;

// Uses default endpoint
jikanClient = new Jikan();

//In both cases, client uses custom endpoint
jikanClient = new Jikan("<url_to_your_instance>");
jikanClient = new Jikan(new Uri("<url_to_your_instance>"));
```

You can also provide custom `HttpClient` with preconfigured [HttpMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpmessagehandler?view=net-5.0), make `HttpClient` resilient with [Polly](https://github.com/App-vNext/Polly) for example etc. You are still responsible for providing correct endpoint url within `HttpClient`.

```csharp
//Create instance of HttpClient and pass it to the constructor.
var httpClient = new HttpClient
{
     BaseAddress = new Uri("<url_to_your_instance>")
};
IJikan jikanClient= new Jikan(httpClient);
```

Before applying your own Jikan REST API endpoint to jikan.net library, it's best to check if your instance is working properly. This can be checked through sending simple request via web browser, for example pasting `<url_to_your_instance>/anime/1` to search bar.









