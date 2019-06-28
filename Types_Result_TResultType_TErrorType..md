## Result\<TResultType, TErrorType\>
Represents a result returned from a service method with return type `void`. Similar to `Result<TResultType>`, except the `ErrorDetails` property is now of type `TErrorType`. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | TResultType | Represents the state of the result. |
| ErrorDetails | TErrorType            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TResultType   | Result\<TResultType, TErrorType\> | 
| TErrorType   | Result\<TResultType, TErrorType\> | 
| SuccessResult   | Result\<TResultType, TErrorType\> | 
| FailureResult   | Result\<TResultType, TErrorType\> | 
| InconclusiveResult   | Result\<TResultType, TErrorType\> | 
| Result\<TResultType, TErrorType\>   | DataResult<TData, TResultType, TErrorType> | 