## Basic Installation

Install the [NuGet package](https://www.nuget.org/packages/ServiceLayer): 

```
Install-Package ServiceLayer
```

Add a `using` statement to the top of your "service" classes:

```csharp
using ServiceLayer;
```

You are now able to use all the ServiceLayer features.

### ASP.NET Core integration

You can use the standard ServiceLayer functionality with your ASP.NET Core applications, but there is a separate NuGet package containing useful features which streamline integration between your ```Controller``` classes and "service" classes.

To use these features, install the [NuGet package](https://www.nuget.org/packages/ServiceLayer.Core): 

```
Install-Package ServiceLayer.Core
```

Add a using statement to the top of your ```Controller``` classes: 

```csharp
using ServiceLayer.Core;
```

You are then able to use all of the ASP.NET Core integration features. 
