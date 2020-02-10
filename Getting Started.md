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

## Writing service methods

### Default result types (Success or Failure)

Maybe an example like writing a document to file? It either works or doesn't. 

Ideas: 

Having a method that merges multiple documents and if it doesn't complete int a certain time it's inconclusive.

Can maybe use same method for showing getting rid of custom exception handling with different types of file IO.

Use IO example for showing coupling between business logic and hosting logic, i.e. having business logic in controllers or controller logic in service method.

Use the IO example for showing a system needing required knowledge of different IO exceptions.

Add an example showing Inconclusive results.

Another idea for layout is to first talk about all the ways of writing methods with no return types, then write about all the ways of writing methods with return types.

#### No return type
[Example here showing how you replace void with Result]

Add a note explaining how you can use "new Result" or "this.Result".
Add a note explaining how you can use this.Success or this.Failure or this.Inconclusive.
or new SuccessResult or new FailureResult or new InconclusiveResult.

Show how you can return ErrorDetails objects when dealing with failure.


#### With return type
[Example here showing how you replace your return type with DataResult\<TData\>]

Add a note explaining how you can use "new DataResult" or "this.DataResult"

Show how you can return ErrorDetails objects when dealing with failure.

### Custom result types

#### No return type
[Example here for Result\<TResultType\> showing how you can use an enum for result types instead of the custom ResultTypes enum]

Add a note explaining how you can use "new Result" or "this.Result"

Show how you can return ErrorDetails objects when dealing with failure.

#### With return type
[Example here for DataResult\<TData, TResultType\> showing how you can return data plus a custom result type.]


### Return types
ServiceLayer provides the following some powerful types which make developing service methods incredibly easy:

- **Result**
- **Result\<TResultType\>**
- **Result\<TResultType, TErrorType\>**
- **DataResult\<TData\>**
- **DataResult\<TData, TResultType\>**
- **DataResult\<TData, TResultType, TErrorType\>**
