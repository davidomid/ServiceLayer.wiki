ServiceLayer provides some powerful types which make developing service methods incredibly easy.

Each type contains useful properties for checking the status, return type and errors returned from a service method. These types also have useful implicit conversions between each other, minimising boilerplate code when converting between types.

- [**ResultType**](#resulttype)
- [**Result**](#result)
- [**Result\<TResultType\>**](#resulttresulttype)
- [**Result\<TResultType, TErrorType\>**](#resulttresulttype-terrortype)
- [**DataResult\<TData\>**](#dataresulttdata)
- [**DataResult\<TData, TResultType\>**](#dataresulttdata-tresulttype)
- [**DataResult\<TData, TResultType, TErrorType\>**](#dataresulttdata-tresulttype-terrortype)
- [**SuccessResult**](#successresult)
- [**SuccessResult\<TData\>**](#successresulttdata)
- [**FailureResult**](#failureresult)
- [**FailureResult\<TErrorType\>**](#failureresultterrortype)
- [**InconclusiveResult**](#inconclusiveresult)

-----

## Service Results

### ResultType
The default enum representing the status of a result returned from a service method.

#### Values
| Name         | Description       |
|--------------|-------------------|
|	Success	   | Indicates that the result is a success. |
|	Failure	   | Indicates that the result is a failure. |
|	Inconclusive | Indicates that the result is neither a success or a failure. **This is the default value.**				   |

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| ResultType   | Result			   | 
| ResultType   | DataResult\<TData\> | 

-----

### Result
Represents a result returned from a service method with return type `void`. Contains enough information to determine if the call to your service was a success, failure or inconclusive.

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | ResultType		   | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if the ResultType is Success.                                       |

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| ResultType   | Result			   | 

-----

### Result\<TResultType\>
Represents a result returned from a service method with return type `void`. Similar to `Result`, except the `ResultType` property is now of type `TResultType`. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | TResultType       | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TResultType   | Result\<TResultType\> | 
| SuccessResult   | Result\<TResultType\> | 
| FailureResult   | Result\<TResultType\> | 
| InconclusiveResult   | Result\<TResultType\> | 
| Result\<TResultType\> | DataResult\<TData, TResultType\> | 

-----

### Result\<TResultType, TErrorType\>
Represents a result returned from a service method with return type `void`. Similar to `Result<TResultType>`, except the `ErrorDetails` property is now of type `TErrorType`. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | TResultType | Represents the state of the result. |
| ErrorDetails | TErrorType            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TResultType   | Result\<TResultType, TErrorType\> | 
| TErrorType   | Result\<TResultType, TErrorType\> | 
| SuccessResult   | Result\<TResultType, TErrorType\> | 
| FailureResult   | Result\<TResultType, TErrorType\> | 
| InconclusiveResult   | Result\<TResultType, TErrorType\> | 
| Result\<TResultType, TErrorType\>   | DataResult<TData, TResultType, TErrorType> |

-----

### DataResult\<TData\>
Represents a result returned from a service method with return type `TData`. Similar to `Result<ResultType, object>`, except for the addition of the `Data` property. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Data   | TData | Represents the data returned from the service method. This would be the type used as the return type of the method before using ServiceLayer. |
| ResultType   | ResultType | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if the ResultType is Success.                                   |

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData   | DataResult\<TData\> | 
| ResultType   | DataResult\<TData\> | 
| FailureResult   | DataResult\<TData\> | 
| InconclusiveResult   | DataResult\<TData\> | 


----- 

### DataResult\<TData, TResultType\>
Represents a result returned from a service method with return type `TData`. Similar to `DataResult<TData>`, except the `ResultType` property is now of type `TResultType`. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Data   | TData | Represents the data returned from the service method. This would be the type used as the return type of the method before using ServiceLayer. |
| ResultType   | TResultType       | Represents the state of the result. |
| ErrorDetails | object            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   | 

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData   | DataResult\<TData, TResultType\> | 
| TResultType   | DataResult\<TData, TResultType\> | 
| Result\<TResultType\>   | DataResult\<TData, TResultType\> | 
| FailureResult   | DataResult\<TData, TResultType\> | 
| InconclusiveResult   | DataResult\<TData, TResultType\> | 
| SuccessResult\<TData\>   | DataResult\<TData, TResultType\> | 

-----

### DataResult\<TData, TResultType, TErrorType\>
Represents a result returned from a service method with return type `TData`. Similar to `DataResult<TData, TResultType>`, except the `ErrorDetails` property is now of type `TErrorType`. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Data   | TData | Represents the data returned from the service method. This would be the type used as the return type of the method before using ServiceLayer. |
| ResultType   | TResultType       | Represents the state of the result. |
| ErrorDetails | TErrorType            | Represents any error information associated with the result.                                                      |
| IsSuccessful | boolean           | Returns true if ResultType is convertible to ResultType.Success.                                   |       

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData   | DataResult\<TData, TResultType, TErrorType\> | 
| TResultType   | DataResult\<TData, TResultType, TErrorType\> | 
| TErrorType   | DataResult\<TData, TResultType, TErrorType\> | 
| FailureResult\<TErrorType\>   | DataResult\<TData, TResultType, TErrorType\> | 
| InconclusiveResult   | DataResult\<TData, TResultType, TErrorType\> | 
| SuccessResult\<TData\>   | DataResult\<TData, TResultType, TErrorType\> | 
| Result\<TResultType, TErrorType\>   | DataResult\<TData, TResultType, TErrorType\> | 

-----

### SuccessResult
Represents a `Result` where `ResultType` is `Success`.

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| SuccessResult | Result\<TResultType\> | 
| SuccessResult | Result\<TResultType, TErrorType\> | 

-----

### SuccessResult\<TData\>
Represents a `DataResult<TData>` where `ResultType` is `Success`. 

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TData        | SuccessResult\<TData\> | 
| SuccessResult\<TData\>     | DataResult\<TData, TResultType\> | 
| SuccessResult\<TData\>     | DataResult\<TData, TResultType, TErrorType\> | 

-----

### FailureResult
Represents a `Result` where `ResultType` is `Failure`.

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| FailureResult | Result\<TResultType\> | 
| FailureResult | DataResult\<TData\> | 
| FailureResult | DataResult\<TData, TResultType\> |

-----

### FailureResult\<TErrorType\>
Represents a `FailureResult` where `ErrorDetails` is of type `TErrorType`.

#### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| TErrorType | FailureResult\<TErrorType\> | 
| FailureResult\<TErrorType\> | Result\<TResultType, TErrorType\> | 
| FailureResult\<TErrorType\> | DataResult\<TData, TResultType, TErrorType\> | 

----- 

### InconclusiveResult
Represents a `Result` where `ResultType` is `Inconclusive`.

##### Implicit operators

| Source Type  | Destination Type  | 
|--------------|-------------------|
| InconclusiveResult | Result\<TResultType\> | 
| InconclusiveResult | Result\<TResultType, TErrorType\> | 
| InconclusiveResult | DataResult\<TData\> | 
| InconclusiveResult | DataResult\<TData, TResultType\> |
| InconclusiveResult | DataResult\<TData, TResultType, TErrorType\> |

----- 

## Attributes

### SuccessAttribute
This attribute is a `ResultTypeAttribute` which maps the source enum value to `ResultType.Success`.

Use this attribute to mark enum values which should be considered successful result types. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| IsDefault    | boolean           | If set to true, `ResultType.Success` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the `SuccessAttribute`. |

-----
 
### FailureAttribute
This attribute is a `ResultTypeAttribute` which maps the source enum value to `ResultType.Failure`.

Use this attribute to mark enum values which should be considered failure result types. 

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| IsDefault    | boolean           | If set to true, `ResultType.Failure` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the `FailureAttribute`. |

-----

### InconclusiveAttribute
This attribute is a `ResultTypeAttribute` which maps the source enum value to `ResultType.Inconclusive`.

Use this attribute to mark enum values which should be considered inconclusive result types. 

**By default, unless otherwise specified, ServiceLayer will consider an enum value to be an inconclusive result type.**

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| IsDefault    | boolean           | If set to true, `ResultType.Inconclusive` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the `InconclusiveAttribute`. |

----- 

### ResultTypeAttribute
This attribute is used for annotating a source enum value with a destination value which it can be mapped to.

For example, you can convert between the source value and destination value, or from the destination value to the source value.

#### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | Enum		       | **Required.** The destination value which the source enum value can be converted to. |
| IsDefault    | boolean           | If set to true, a value of the given `ResultType` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the same destination value. |

-----

### DefaultResultTypeAttribute
This attribute is used for annotating the default result type of an enum type.

Converting from another result type will return the value annotated with this attribute, if no other value can be determined. 

-----

