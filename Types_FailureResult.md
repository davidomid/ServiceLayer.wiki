## FailureResult
Represents a `Result` where `ResultType` is `Failure`.

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| FailureResult | Result\<TResultType\> | 
| FailureResult | DataResult\<TData\> | 
| FailureResult | DataResult\<TData, TResultType\> |