## InconclusiveResult
Represents a `Result` where `ResultType` is `Inconclusive`.

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| InconclusiveResult | Result\<TResultType\> | 
| InconclusiveResult | Result\<TResultType, TErrorType\> | 
| InconclusiveResult | DataResult\<TData\> | 
| InconclusiveResult | DataResult\<TData, TResultType\> |
| InconclusiveResult | DataResult\<TData, TResultType, TErrorType\> | 