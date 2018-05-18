# Getting started

## Installation

Before start using jikan.net library, it has to be added to project. You can either download and compile source code or (what is suggested) download nuget from gallery using nuget Package Manager or .NET CLI.

### Package manager

```
PM> Install-Package JikanDotNet -Version 1.0.1
```

### .NET CLI

```
>dotnet add package JikanDotNet --version 1.0.1
```

Then restore dependencies:
```
>dotnet restore
```

## Initialization

To bea ble to call requests, `Jikan' object has to be initialized first.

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

