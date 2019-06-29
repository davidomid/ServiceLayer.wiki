## FailureResult\<TErrorType\>
Represents a `FailureResult` where `ErrorDetails` is of type `TErrorType`.

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TErrorType | FailureResult\<TErrorType\> | 
| FailureResult\<TErrorType\> | Result\<TResultType, TErrorType\> | 
| FailureResult\<TErrorType\> | DataResult\<TData, TResultType, TErrorType\> | 