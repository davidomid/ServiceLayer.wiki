## InconclusiveAttribute
This attribute is a `ResultTypeAttribute` which maps the source enum value to `ResultType.Inconclusive`.

Use this attribute to mark enum values which should be considered inconclusive result types. 

**By default, unless otherwise specified, ServiceLayer will consider an enum value to be an inconclusive result type.**

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| IsDefault    | boolean           | If set to true, `ResultType.Inconclusive` will be converted to the annotated enum value by default.<br>This is useful when you have multiple values in the source enum annotated with the `InconclusiveAttribute`. |