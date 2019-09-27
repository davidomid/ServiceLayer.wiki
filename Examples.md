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

     if (!_authService.IsAccessTokenValid()) throw new InvalidAccessTokenException();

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

#### Leaky abstractions
Your API  controller method, or in fact any other consumers of  your `GetDocument` method, require knowledge of the internal workings of a specific implementation of that method. This is a [leaky abstraction](https://en.wikipedia.org/wiki/Leaky_abstraction). 

Any consumers of your `GetDocument` method need to know about the specific exceptions which might be thrown be thrown, and for which scenarios they occur. 
What happens if the exception types thrown by your method change? For example, what if instead of `ValidationException`, you decide to throw an `ArgumentNullException`? How would your API controller, or any other possible consumers of your method, know about this change? Even if someone notices the exception type has changed, how would they know it's meant to correspond to a 400 (Bad Request) API response?How are they meant to know that the method will no longer throw a `ValidationException` and they should stop trying to catch it? What if you're maintaining both the `GetDocument` method, and any other code in your own codebase which calls that method? You would need to go through every usage of that method and make sure the correct exceptions are being handled. 

In general we have a problem where we can't change the implementation without worrying about the code which consumes it. We also can't consume an implementation of the method without having to worry about how it's written. 

#### High cyclomatic complexity
The API controller has high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity), due to the number of different catch blocks. In other words, it's ugly to maintain and write unit tests for. 

#### Excessive exception handling can be bad for performance
While exception handling itself isn't very slow, writing exception handling in this way to handle error conditions across all of your code can lead to performance problems. Jon Skeet did a good write-up on this [here](https://jonskeet.uk/csharp/exceptions2.html).

#### Exceptions shouldn't be used for normal flow of control
It's generally considered bad practice to use exceptions for normal control of flow. Except for genuine system failures, code should not throw exceptions.  Krzysztof Cwalina wrote a great blog post outlining guidelines for exception throwing [here](https://blogs.msdn.microsoft.com/kcwalina/2005/03/16/design-guidelines-update-exception-throwing/).

## Problem: Your hosting logic is coupled to your business logic

A common problem developers encounter is having their application hosting layer coupled to their business logic.

Your business logic could be hosted by a number of different types of application, such a web API, console application, WPF desktop application, Xamarin mobile application, etc. 

Depending on the result returned from your service, you need a different API response. However, this code has poor cyclomatic complexity due to the switch statement, 


### "Before" and "After" using ServiceLayer




#### Your API Controller
##### Before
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
##### After
```csharp
[HttpGet]
public ActionResult<Document> Get(string documentPath, string accessToken)
{
    return _documentStorageService.GetDocument(documentPath, accessToken).ToActionResult();
}
```

#### Your service
##### Before
```csharp
public Document GetDocument(string documentPath, string accessToken)
{
    if (documentPath == null) throw new ValidationException("Document path is required.");
    if (accessToken == null) throw new ValidationException("Access token is required.");
    if (!_authService.IsAccessTokenValid()) throw new InvalidAccessTokenException();
    if (!File.Exists(documentPath)) return null;
    string json = File.ReadAllText(documentPath);
    Document document = JsonConvert.DeserializeObject<Document>(json);
    return document;
}
```
##### After
```csharp
public DataResult<Document, DocumentStorageResultType, string> GetDocument(string documentPath, string accessToken)
{
    if (documentPath == null) return this.Result(DocumentStorageResultType.ValidationError, "Document path is required.");
    if (accessToken == null) return this.Result(DocumentStorageResultType.ValidationError, "Access token is required.");
    if (!_authService.IsAccessTokenValid()) return DocumentStorageResultType.InvalidAccessToken;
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