#### [ServiceLayer](API-Reference.md 'API-Reference')
### [ServiceLayer](ServiceLayer.md 'ServiceLayer')
## FailureAttribute Class
This attribute maps the source enum value to the [ServiceLayer.ResultType.Failure](https://docs.microsoft.com/en-us/dotnet/api/ServiceLayer.ResultType.Failure 'ServiceLayer.ResultType.Failure') result type.



Use this attribute to mark enum values which should be considered failure result types.
```csharp
public class FailureAttribute : ServiceLayer.ResultTypeAttribute
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.Attribute](https://docs.microsoft.com/en-us/dotnet/api/System.Attribute 'System.Attribute') &#129106; [ResultTypeAttribute](ResultTypeAttribute.md 'ServiceLayer.ResultTypeAttribute') &#129106; FailureAttribute  

| Constructors | |
| :--- | :--- |
| [FailureAttribute()](FailureAttribute_FailureAttribute().md 'ServiceLayer.FailureAttribute.FailureAttribute()') | Initializes a new instance of the [FailureAttribute](FailureAttribute.md 'ServiceLayer.FailureAttribute') class<br/> |
#### See Also
- [ResultTypeAttribute](ResultTypeAttribute.md 'ServiceLayer.ResultTypeAttribute')
