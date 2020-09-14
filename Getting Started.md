## Installation

Install the [NuGet package](https://www.nuget.org/packages/ServiceLayer): 

```
Install-Package ServiceLayer
```

Add a `using` statement and the `IService` interface to your "service" classes, which will be sh
For example, here's a service class called `ExampleService`:

```csharp
using ServiceLayer;
public class ExampleService : IService
{
    // Your class here
}
```

You are now able to use all of the ServiceLayer features to write beautiful service methods.

### ASP.NET Core integration

For ASP.NET Core projects, please see the separate [installation guide](https://github.com/davidomid/ServiceLayer/wiki/ASP.NET-Core-Integration#Installation).

## Writing beautiful service methods

### Simple success or failure scenarios

This method returns either a `SuccessResult`, or a `FailureResult` object.
This can be great for determining whether or not a method was successful or encountered an error, without relying on throwing exceptions.

```csharp
public Result DoOperation()
{
    try
    {
        // Some sort of operation here
        return this.Success();
    }
    catch
    {
        return this.Failure();
    }
}
```
The `Result` object returned by the `DoOperation` method has a `ResultType` property which will have a value of either `Success` or `Failure`.

#### Returning error details

You can add error details to the `FailureResult` such as the exception message like this: 

```csharp
public Result DoOperationWithErrorMessage()
{
    try
    {
        // Some sort of operation here
        return this.Success();
    }
    catch(Exception ex)
    {
        return this.Failure(ex.Message);
    }
}
```

The returned `Result` object contains an `ErrorDetails` property which will contain the exception message.

The `ErrorDetails` provided can be of any type.

##### Multiple errors
The `Failure` method takes as many objects of as many types as you wish.

These are all visible by reading the `ErrorDetails` property of the returned `Result`. 

```csharp
public Result DoOperationWithMultipleErrors()
{
    try
    {
        // Some sort of operation here
        return this.Success();
    }
    catch (Exception ex)
    {
        return this.Failure(ex.Message, "error 2", 3, false);
    }
}
```