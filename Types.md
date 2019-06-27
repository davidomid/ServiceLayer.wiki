## Result
Represents a basic result returned from a service method. Contains enough information to determine if the call to your service was a success, failure or inconclusive.

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | ResultType (Enum) | Represents the state of the result. Possible values are Success, Failure and Inconclusive. This is overridden in derived types. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if the ResultType is Success. This is useful for derived types.                                      |

### Implicit operators


## Result<TResultType>
Represents a result returned from a service method. Identical to `Result`, except the `ResultType` property is now of type `TResultType`. 

### Properties

### Implicit operators


## Result<TResultType, TErrorType>

### Properties

### Implicit operators


## DataResult<TData>

### Properties

### Implicit operators


## DataResult<TData, TResultType>

### Properties

### Implicit operators


## DataResult<TData, TResultType, TErrorType>

### Properties

### Implicit operators
