## Result
Represents a basic result returned from a service method. Contains enough information to determine if the call to your service was a success, failure or inconclusive.

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | ResultType (Enum) | Represents the state of the result. Possible values are Success, Failure and Inconclusive. This is overridden in derived types. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if the ResultType is Success. This is useful for derived types.                                      |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| ResultType   | Result			   | 