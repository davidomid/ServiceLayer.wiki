## Result\<TResultType\>
Represents a result returned from a service method with return type `void`. Similar to `Result`, except the `ResultType` property is now of type `TResultType`. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | TResultType       | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TResultType   | Result\<TResultType\> | 
| SuccessResult   | Result\<TResultType\> | 
| FailureResult   | Result\<TResultType\> | 
| InconclusiveResult   | Result\<TResultType\> | 
| Result\<TResultType\> | DataResult\<TData, TResultType\> | 