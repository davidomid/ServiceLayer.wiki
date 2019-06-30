## SuccessAttribute
This attribute is a `ResultTypeAttribute` which maps the source enum value to `ResultType.Success`.

Use this attribute to mark enum values which should be considered successful result types. 

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| IsDefault    | boolean           | If set to true, `ResultType.Success` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the `SuccessAttribute`. |