Documentation still to be aded for ASP.NET Core Integration including:

- ControllerBaseExtensions
- ResultExtensions
- HttpStatusCodeToResultTypesConverter
- ResultTypesToHttpStatusCodeConverter
- ActionResultFactory
- Links to example code


## Installation

You can use the standard ServiceLayer functionality with your ASP.NET Core applications, but there is a separate NuGet package containing useful features which streamline integration between your ```Controller``` classes and "service" classes.

To use these features, install the [NuGet package](https://www.nuget.org/packages/ServiceLayer.Core): 

```
Install-Package ServiceLayer.Core
```

You then need to make sure you install the `AspNetCorePlugin` plugin.
This plugin installs the result type converters necessary for converting between result types and HTTP status codes automatically. 
The best place to install this is in your application startup, such as in the `ConfigureServices` method:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Your other service configuration here
    ServiceLayerConfig.Plugins.Install(new AspNetCorePlugin());
}
```

Now add `using` statements to the top of your ```Controller``` classes: 

```csharp
using ServiceLayer.Core;
```

You are then able to use all of the ASP.NET Core integration features. 

