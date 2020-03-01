## Installation

Install the [NuGet package](https://www.nuget.org/packages/ServiceLayer): 

```
Install-Package ServiceLayer
```

Add a `using` statement and the `IService` interface to your "service" classes.
For example, here's a service class called `DocumentService`:

```csharp
using ServiceLayer;
public class DocumentService : IService
{
    // Your class here
}
```

You are now able to use all of the ServiceLayer features to write beautiful service methods.

### ASP.NET Core integration

For ASP.NET Core projects, please see the separate [installation guide](https://github.com/davidomid/ServiceLayer/wiki/ASP.NET-Core-Integration#Installation).