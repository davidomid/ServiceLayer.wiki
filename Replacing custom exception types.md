Consider the following `GetDocument` service method and API action which calls it, before and after using ServiceLayer. 

### Before

#### The service method
```csharp
public Document GetDocument(string documentPath, string accessToken)
{
    if (documentPath == null)
    {
        throw new ValidationException("Document path is required.");
    }
    if (accessToken == null)
    {
        throw new ValidationException("Access token is required.");
    }

    if (!_authService.IsAccessTokenValid(accessToken))
    {
        throw new InvalidAccessTokenException();
    }
    if (!File.Exists(documentPath))
    {
        return null;
    }

    string json = File.ReadAllText(documentPath);
    Document document = JsonConvert.DeserializeObject<Document>(json);
    return document;
}
```

#### The API action
```csharp
[HttpGet]
public ActionResult<Document> Get(string documentPath, string accessToken)
{
    try
    {
        Document document = _documentService.GetDocument(documentPath, accessToken);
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

### After

#### The service method

```csharp
public DataResult<Document, DocumentStorageResultType, string> GetDocument(string documentPath, string accessToken)
{
    if (documentPath == null)
    {
        return this.Result(DocumentStorageResultType.ValidationError, "Document path is required.");
    }

    if (accessToken == null)
    {
        return this.Result(DocumentStorageResultType.ValidationError, "Access token is required.");
    }

    if (!_authService.IsAccessTokenValid(accessToken))
    {
        return DocumentStorageResultType.InvalidAccessToken;
    }
    if (!File.Exists(documentPath)) {return DocumentStorageResultType.FileNotFound;}
    try
    {
        string json = File.ReadAllText(documentPath);
        Document document = JsonConvert.DeserializeObject<Document>(json);
        return document;
    }
    catch
    {
        return "An unexpected error occurred while retrieving the document."; 
    }
}
```

#### The API action

```csharp
[HttpGet]
public ActionResult<Document> Get(string documentPath, string accessToken)
{
    return _documentStorageService.GetDocument(documentPath, accessToken).ToActionResult();
}
```

**Please note that writing an API action in this way requires ASP.NET Core integration to be set up and a custom result type converter to be installed.**