## DataResult\<TData\>
Represents a result returned from a service method with return type `TData`. Similar to `Result<ResultType, object>`, except for the addition of the `Data` property. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Data   | TData | Represents the data returned from the service method. This would be the type used as the return type of the method before using ServiceLayer. |
| ResultType   | ResultType | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if the ResultType is Success.                                   |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData   | DataResult\<TData\> | 
| ResultType   | DataResult\<TData\> | 
| FailureResult   | DataResult\<TData\> | 
| InconclusiveResult   | DataResult\<TData\> | 