## IPluginContext

This interface provides access to instances of `IPluginCollection` and `IResultTypeConverterCollection`. An instance of this interface is available via the `PluginContext` property of the `Plugin` class.

This allows you to retrieve and manipulate the plugins and result type converters which are installed by ServiceLayer, from within the installation and uninstallation logic of your custom plugins.

### Properties
| Name         | Type              | 
|--------------|-------------------|
| ResultTypeConverters   | IResultTypeConverterCollection                      |
| Plugins   | IPluginCollection |
