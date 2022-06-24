# Getting started

## Installation

Before start using jikan.net library, it has to be added to project. You can either download and compile source code or (what is suggested) download nuget from gallery using nuget Package Manager or .NET CLI.

### Package manager

```
PM> Install-Package JikanDotNet
```

### .NET CLI

```
>dotnet add package JikanDotNet
```

Then restore dependencies:
```
>dotnet restore
```

## Initialization

To be able to call requests, `Jikan' object has to be initialized first. For more reference, see <a href="Jikan-Class">Jikan Class</a>.

### C#

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan();
```

### VB.NET

```vbnet
Dim jikan As Jikan

' Initialize JikanWrapper
jikan = New Jikan()
```

## Dependency Injection

Jikan.net can be also registered for dependency injection libraries:

### Autofac

```csharp
public class YourModule: Module
{
    public override void Load(ContainerBuilder builder)
    {
         builder.RegisterType<Jikan>().As<IJikan>();
    }
}
```

### Ninject

```csharp
public class YourModule: NinjectModule
{
    public override void Load()
    {
        builder.Bind<IJikan>().To<Jikan>();
    }
}
```

### Microsoft.Extensions

```csharp
var services = new ServiceCollection()
    .AddSingleton<IJikan, Jikan>()
    .BuildServiceProvider();
```

You can use  HttpClientFactory pattern to inject your own http client to Jikan instance:

```csharp
services.AddHttpClient<IJikan, Jikan>(client => {
  client.Timeout = TimeSpan.FromSeconds(10);
  client.BaseAddress = new Uri(/* your endpoint */)
});
```

Read for more benefits https://docs.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/use-httpclientfactory-to-implement-resilient-http-requests