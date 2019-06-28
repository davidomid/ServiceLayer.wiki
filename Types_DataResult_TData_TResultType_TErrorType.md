## DataResult\<TData, TResultType, TErrorType\>
Represents a result returned from a service method with return type `TData`. Similar to `DataResult<TData, TResultType>`, except the `ErrorDetails` property is now of type `TErrorType`. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Data   | TData | Represents the data returned from the service method. This would be the type used as the return type of the method before using ServiceLayer. |
| ResultType   | TResultType       | Represents the state of the result. |
| ErrorDetails | TErrorType            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |                               |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData   | DataResult\<TData, TResultType, TErrorType\> | 
| TResultType   | DataResult\<TData, TResultType, TErrorType\> | 
| TErrorType   | DataResult\<TData, TResultType, TErrorType\> | 
| FailureResult\<TErrorType\>   | DataResult\<TData, TResultType, TErrorType\> | 
| InconclusiveResult   | DataResult\<TData, TResultType, TErrorType\> | 
| SuccessResult\<TData\>   | DataResult\<TData, TResultType, TErrorType\> | 
| Result\<TResultType, TErrorType\>   | DataResult\<TData, TResultType, TErrorType\> | 