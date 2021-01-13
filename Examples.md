The best way of demonstrating the benefits of using ServiceLayer is so provide a full example of a typically situation a developer might find themselves in, the common problems they might encounter and the way they can be solved.

## The scenario

Consider the following scenario...

You need to write a new endpoint for your .NET Core API, which will return information about "documents" to a client. 

Your API method needs to receive two parameters:

- A `documentPath` string, which corresponds to the location of a document. 
- An `accessToken` string, which determines of a client has permission to access documents.

Your API should return the following responses:

- **200 (OK)** and a `Document` object, if the `documentPath` is for a valid document location and the `accessToken` is valid.
- **404 (Not Found)** if no document exists at the given `documentPath` but the `accessToken` is valid. 
- **400 (Bad Request)** with the error message "Document path is required." if the `documentPath` isn't provided.
- **400 (Bad Request)** with the error message "Access token is required." if the `accessToken` isn't provided.
- **403 (Forbidden)** if the `accessToken` isn't valid.
- **500 (Internal Service Error)** with the error message "An unexpected error occurred while retrieving the document." if any other problems occur. 
 
 You obviously don't want all of your business logic inside your controller method, as you want to follow best practices. Therefore, you decide to create a `DocumentService` class with a `GetDocument` method, containing your business logic.

**The real question now is - what's the best way of returning the different responses from your `GetDocument` method, in such a way that your API can easily respond correctly?** 

**There are two common approaches. Let's look at the pros and cons of each one.** 

## Approach 1: using exception handling

You've decided that if a document doesn't exist, your `GetDocument` method should just return null. For every other problem, it should throw a particular type of exception. 

That approach looks like this:

 ```csharp
 public Document GetDocument(string documentPath, string accessToken)
 {
     if (documentPath == null) throw new ValidationException("Document path is required.");
     if (accessToken == null) throw new ValidationException("Access token is required.");

     if (!_authService.IsAccessTokenValid(accessToken)) throw new InvalidAccessTokenException();

     if (!File.Exists(documentPath)) return null;

     string json = File.ReadAllText(documentPath);
     Document document = JsonConvert.DeserializeObject<Document>(json);
     return document;
 }
 ```

 Your API controller might then look like this:

```csharp
[HttpGet]
public ActionResult<Document> Get(string documentPath, string accessToken)
{
    try
    {
        Document document = _documentStorageService.GetDocument(documentPath, accessToken);
        if (document == null)
        {
            return NotFound();
        }

        return Ok(document);
    }
    catch (ValidationException validationException)
    {
        return BadRequest(validationException.ValidationResult.ErrorMessage);
    }
    catch (InvalidAccessTokenException)
    {
        return Forbid();
    }
    catch (Exception)
    {
        return StatusCode(500, "An unexpected error occurred while retrieving the document.");
    }
}
```
### Problems

#### High cyclomatic complexity
The API controller has high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity), due to the number of different catch blocks. In other words, it's ugly to maintain and write unit tests for. 

#### Leaky abstractions
Your API  controller method, or in fact any other consumers of  your `GetDocument` method, require knowledge of the internal workings of a specific implementation of that method. This is a [leaky abstraction](https://en.wikipedia.org/wiki/Leaky_abstraction). 

Any consumers of your `GetDocument` method need to know about the specific exceptions which might be thrown be thrown, and for which scenarios they occur. 
What happens if the exception types thrown by your method change? For example, what if instead of `ValidationException`, you decide to throw an `ArgumentNullException`? How would your API controller, or any other possible consumers of your method, know about this change? Even if someone notices the exception type has changed, how would they know it's meant to correspond to a 400 (Bad Request) API response?How are they meant to know that the method will no longer throw a `ValidationException` and they should stop trying to catch it? What if you're maintaining both the `GetDocument` method, and any other code in your own codebase which calls that method? You would need to go through every usage of that method and make sure the correct exceptions are being handled. 

In general we have a problem where we can't change the implementation without worrying about the code which consumes it. We also can't consume an implementation of the method without having to worry about how it's written. 

#### Requiring custom exception classes 
For deciding whether to return a "Bad Request" or "Forbidden" response, the above solution uses a custom `InvalidAccessTokenException` class. If you use a similar approach across your whole solution, you may find yourself creating a lot of custom exception classes in order to deal with the growing number of different scenarios. Again, you have the problem of your consumers needing to know which exception types are thrown for each scenario, plus the overhead of having to create all of these classes when the majority of them are actually trivial. 

#### Excessive exception handling can be bad for performance
While exception handling itself isn't very slow, writing exception handling in this way to handle error conditions across all of your code can lead to performance problems. Jon Skeet did a good write-up on this [here](https://jonskeet.uk/csharp/exceptions2.html).

#### Exceptions shouldn't be used for normal flow of control
It's generally considered bad practice to use exceptions for normal control of flow. Except for genuine system failures, code should not throw exceptions.  Krzysztof Cwalina wrote a great blog post outlining guidelines for exception throwing [here](https://blogs.msdn.microsoft.com/kcwalina/2005/03/16/design-guidelines-update-exception-throwing/).

#### General coupling of the hosting layer with the business logic
In this particular example, we're exposing our business logic with a web API method. API methods should be as thin as possible, containing the minimal amount of logic for making sure HTTP requests are responded to. It should be easy to set up a new API which uses this service, or perhaps create a new API method for a different version, or setting up a new consumer completely (such as a console application, desktop application or mobile application) which may need to respond to the same result types but with a different mechanism. One of the problems with having any logic in the API method is that we would likely have to duplicate this logic when implementing a new consumer.

The API logic above which determines the HTTP response type is difficult to migrate to a different location however, as we're using exceptions and the try-catch block for control and flow. Writing a method which returns an `ActionResult` when given either a `Document`, `null`, or an `Exception`  would be messy.


## Approach 2: using custom "result" classes

You've decided not to rely on exception handling for control of flow and instead have opted for creating a class which represents a result of a call to your method. This class would contain the return type, data and error details like this:

```csharp
public class GetDocumentResult
{
    public Document Document { get; set; }
    public DocumentStorageResultType ResultType { get; set; }
    public string ErrorMessage { get; set; }

    public GetDocumentResult(DocumentStorageResultType resultType, Document document = null, string errorMessage = null)
    {
        ResultType = resultType;
        Document = document;
        ErrorMessage = errorMessage;
    }
}
```
Where `DocumentStorageResultType` is an `enum`: 

```csharp
public enum DocumentStorageResultType
{
    UnexpectedError,
    Successful,
    FileNotFound,
    InvalidAccessToken,
    ValidationError
}
```
Your `GetDocument` method looks like this: 

```csharp
public GetDocumentResult GetDocument(string documentPath, string accessToken)
{
    if (documentPath == null) return new GetDocumentResult(DocumentStorageResultType.ValidationError, null, "Document path is required.");
    if (accessToken == null) return new GetDocumentResult(DocumentStorageResultType.ValidationError, null, "Access token is required.");
    if (!_authService.IsAccessTokenValid(accessToken)) return new GetDocumentResult(DocumentStorageResultType.InvalidAccessToken);
    if (!File.Exists(documentPath)) return new GetDocumentResult(DocumentStorageResultType.FileNotFound);
    try
    {
        string json = File.ReadAllText(documentPath);
        Document document = JsonConvert.DeserializeObject<Document>(json);
        return new GetDocumentResult(DocumentStorageResultType.Successful, document);
    }
    catch (Exception)
    {
        return new GetDocumentResult(DocumentStorageResultType.UnexpectedError, null,
            "An unexpected error occurred while retrieving the document.");
    }
}
```
And your API looks like this:
```csharp
[HttpGet]
public ActionResult<Document> Get(string documentPath, string accessToken)
{
    GetDocumentResult result = _documentStorageService.GetDocument(documentPath, accessToken);
    return ConvertToActionResult(result);
}

private ActionResult ConvertToActionResult(GetDocumentResult getDocumentResult)
{
    switch (getDocumentResult.ResultType)
    {
        case DocumentStorageResultType.FileNotFound:
            return NotFound();
        case DocumentStorageResultType.ValidationError:
            return BadRequest(getDocumentResult.ErrorMessage);
        case DocumentStorageResultType.InvalidAccessToken:
            return Forbid();
        case DocumentStorageResultType.UnexpectedError:
            return StatusCode(500, getDocumentResult.ErrorMessage);
        default:
            return Ok(getDocumentResult.Document);
    }
}
```

### Problems 

This works a lot better than the exception handling approach! We've managed to fix a lot of the problems described above, but we still have some other ones.

#### High cyclomatic complexity
The API controller still has high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity), due to the number of different cases in the switch. In other words, it's ugly to maintain and write unit tests for. 

#### Requiring custom result classes and enums for each method
The `GetDocumentResult` class and `DocumentStorageResultType` enum are designed for returning results from the `GetDocument` method only. What happens if we create other methods for handling documents? For example, method which list, create, update and delete documents? We may need separate result classes for each method, i.e. `GetDocumentsResult`, `CreateDocumentResult`, `UpdateDocumentResult`, `DeleteDocumentResult`, etc. unless we feel like they can all share the same result class and enum. 
If you plan on using this approach across all of your services, you may need to create a lot of different types. 

#### Possible ambiguity around success, failure and inconclusive results
As we're no longer throwing exceptions to indicate failure, what now counts as failure? We're now using enum values to represent result types, but how can we easily tell which ones represent success, failure or neither? 
People who speak English might be able to determine that `DocumentStorageResultType.Successful` is a successful result and something like `DocumentStorageResultType.InvalidAccessToken` is a failure, but sometimes this might not be clear from the naming alone, especially in situations where you might have a lot of different values in your enum, where more than one could indicate success. 

#### General coupling of the hosting layer with the business logic
The API logic above is a lot better than the exception handling approach, as it's easy to migrate the response logic to a different class. This is because converting from a particular `GetDocumentResult` object to an `ActionResult` object is absolutely trivial. This is evidenced by us moving the logic to a private method within the same controller, with minimal effort. 
The downside we have right now though is that you would still need to write logic for converting between each particular type of result class and `ActionResult` across your solution. So for example, you would still need some way of converting from a `CreateDocumentResult`, `UpdateDocumentResult` etc. or perhaps converting from a result of a totally different service to an `ActionResult`. This may require writing a lot of different methods for converting between types. 

#### The code is a little verbose 
Regardless of if `GetDocument` is returning a `Document` successfully, an error code or an error code and error message together, we're using the same constructor for creating the `GetDocumentResult` object. This is verbose, especially when we're just returning an error code such as when the document can't be found:

```csharp
new  GetDocumentResult(DocumentStorageResultType.FileNotFound);
```
or in situations where we're returning a simple error message for general, non-specific exceptions:

```csharp
return  new  GetDocumentResult(DocumentStorageResultType.UnexpectedError,  null,  "An unexpected error occurred while retrieving the document.");
```

### "After" using ServiceLayer
##### After
```csharp
[HttpGet]
public ActionResult<Document> Get(string documentPath, string accessToken)
{
    return _documentStorageService.GetDocument(documentPath, accessToken).ToActionResult();
}
```

#### Your service

##### After
```csharp
public DataResult<Document, DocumentStorageResultType, string> GetDocument(string documentPath, string accessToken)
{
    if (documentPath == null) return this.Result(DocumentStorageResultType.ValidationError, "Document path is required.");
    if (accessToken == null) return this.Result(DocumentStorageResultType.ValidationError, "Access token is required.");
    if (!_authService.IsAccessTokenValid(accessToken)) return DocumentStorageResultType.InvalidAccessToken;
    if (!File.Exists(documentPath)) return DocumentStorageResultType.FileNotFound;
    try
    {
        string json = File.ReadAllText(documentPath);
        Document document = JsonConvert.DeserializeObject<Document>(json);
        return document;
    }
    catch (Exception exception)
    {
        return "An unexpected error occurred while retrieving the document."; 
    }
}
```