# Getting started

## Installation

Before start using jikan.net library, it has to be added to project. You can either download and compile source code or (what is suggested) download nuget from gallery using nuget Package Manager or .NET CLI.

### Package manager

```
PM> Install-Package JikanDotNet -Version 1.1.0
```

### .NET CLI

```
>dotnet add package JikanDotNet --version 1.1.0
```

Then restore dependencies:
```
>dotnet restore
```

## Initialization

To be able to call requests, `Jikan' object has to be initialized first. For more reference, see <a href="../Jikan-Class">Jikan Class</a>.

### C#

```csharp
// Initialize JikanWrapper
IJikan jikan = new Jikan(true);
```

### VB.NET

```vbnet
Dim jikan As Jikan

' Initialize JikanWrapper
jikan = New Jikan(True)
```

Jikan.net can be also registered for dependency injection:

### Autofac

```csharp
builder.RegisterType<Jikan>().As<IJikan>();
```

### Microsoft.Extensions

```csharp
var services = new ServiceCollection()
    .AddSingleton<Jikan>();
```