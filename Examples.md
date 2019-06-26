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