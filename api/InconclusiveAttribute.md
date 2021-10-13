#### [ServiceLayer](API-Reference.md 'API-Reference')
### [ServiceLayer](ServiceLayer.md 'ServiceLayer')
## InconclusiveAttribute Class
This attribute maps the source enum value to the [ServiceLayer.ResultType.Inconclusive](https://docs.microsoft.com/en-us/dotnet/api/ServiceLayer.ResultType.Inconclusive 'ServiceLayer.ResultType.Inconclusive') result type.



Use this attribute to mark enum values which should be considered inconclusive result types.

<remarks>By default, unless otherwise specified, ServiceLayer will consider an enum value to be an inconclusive result type.</remarks>
```csharp
public class InconclusiveAttribute : ServiceLayer.ResultTypeAttribute
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.Attribute](https://docs.microsoft.com/en-us/dotnet/api/System.Attribute 'System.Attribute') &#129106; [ResultTypeAttribute](ResultTypeAttribute.md 'ServiceLayer.ResultTypeAttribute') &#129106; InconclusiveAttribute  

| Constructors | |
| :--- | :--- |
| [InconclusiveAttribute()](InconclusiveAttribute_InconclusiveAttribute().md 'ServiceLayer.InconclusiveAttribute.InconclusiveAttribute()') | Initializes a new instance of the [InconclusiveAttribute](InconclusiveAttribute.md 'ServiceLayer.InconclusiveAttribute') class<br/> |
#### See Also
- [ResultTypeAttribute](ResultTypeAttribute.md 'ServiceLayer.ResultTypeAttribute')
