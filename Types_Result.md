## Result
Represents a result returned from a service method with return type `void`. Contains enough information to determine if the call to your service was a success, failure or inconclusive.

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | ResultType		   | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if the ResultType is Success.                                       |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| ResultType   | Result			   | 