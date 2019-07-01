## AnyToAnyResultTypeConverter

Inherit this abstract class to create your own result type converter which converts between any source type and any destination type.

You will need to implement the `Convert` method:

```csharp
public abstract Enum Convert(Enum sourceResultType, Type destinationEnumType);
```

Given a result type and a destination type, you can return a value of the given destination type which it can be mapped to.

If no direct conversion to the destination result type is possible, you can return `null`. ServiceLayer will then automatically fallback to the next valid converter.

If you want to prevent ServiceLayer from falling back to the next converter, you can throw an `Exception`.