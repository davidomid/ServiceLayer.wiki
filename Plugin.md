## Plugin

Inherit this abstract class to create your own ServiceLayer plugin.

Plugins are the backbone of ServiceLayer's extensibility. They allow you to specify mappings between different result types, using converters.
Plugins are also capable of installing and uninstalling other plugins.

### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Name         | string            | **Required.** The name of your plugin. This is used when installing the plugin, to determine if a plugin with the same name is already installed. If one is found, it's automatically uninstalled before installing the new plugin.   |
| Context      | IPluginContext    | This is a static reference shared between all plugins. It allows you to get or set the installed plugins and result type converters. |

### Methods
| Name         | Description                                                                                                       |
|--------------|-------------------------------------------------------------------------------------------------------------------|
| Install      | **Required.** This method contains all of your plugin's installation logic. This method is executed automatically after calling `ServiceLayerConfig.Plugins.Install` and passing an instance of your plugin. |
| Uninstall    | An optional method you can implement, in case your plugin requires any uninstallation logic. |