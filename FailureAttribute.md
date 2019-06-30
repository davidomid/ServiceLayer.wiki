## FailureAttribute
This attribute is a `ResultTypeAttribute` which maps the source enum value to `ResultType.Failure`.

Use this attribute to mark enum values which should be considered failure result types. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| IsDefault    | boolean           | If set to true, `ResultType.Failure` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the `FailureAttribute`. |