## SuccessResult\<TData\>
Represents a `DataResult<TData>` where `ResultType` is `Success`. 

### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData        | `SuccessResult<TData>` | 
| `SuccessResult<TData>`     | `DataResult<TData, TResultType>` | 
| `SuccessResult<TData>`     | `DataResult<TData, TResultType, TErrorType>` | 