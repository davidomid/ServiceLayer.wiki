## ResultTypeAttribute
This attribute is used for annotating a source enum value with a destination value which it can be mapped to.

For example, you can convert between the source value and destination value, or from the destination value to the source value.

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| ResultType   | Enum		       | **Required.** The destination value which the source enum value can be converted to. |
| IsDefault    | boolean           | If set to true, a value of the given `ResultType` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the same destination value. |
