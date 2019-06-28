## DataResult\<TData, TResultType\>
Represents a result returned from a service method with return type `TData`. Similar to `DataResult<TData>`, except the `ResultType` property is now of type `TResultType`. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Data   | TData | Represents the data returned from the service method. This would be the type used as the return type of the method before using ServiceLayer. |
| ResultType   | TResultType       | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |                               |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData   | DataResult\<TData, TResultType\> | 
| TResultType   | DataResult\<TData, TResultType\> | 
| Result\<TResultType\>   | DataResult\<TData, TResultType\> | 
| FailureResult   | DataResult\<TData, TResultType\> | 
| InconclusiveResult   | DataResult\<TData, TResultType\> | 
| SuccessResult\<TData\>   | DataResult\<TData, TResultType\> | 