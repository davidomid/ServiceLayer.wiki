## ResultType
The default enum representing the status of a result returned from a service method.

### Values
| Name         | Description       |
|--------------|-------------------|
|	Success	   | Indicates that the result is a success. |
|	Failure	   | Indicates that the result is a failure. |
|	Inconclusive | Indicates that the result is neither a success or a failure. **This is the default value.**				   |

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| ResultType   | Result			   | 
| ResultType   | DataResult\<TData\> | 