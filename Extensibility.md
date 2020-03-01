## Writing custom plugins
ServiceLayer can be extended by subclassing the [Plugin class](https://github.com/davidomid/ServiceLayer/wiki/Types#plugin). You can then write your own custom installation and uninstallation logic for your plugin, by implementing the `Install` and `Uninstall` methods.

Plugin classes have access to the `Context` property, which is of type [IPluginContext](https://github.com/davidomid/ServiceLayer/wiki/Types#iplugincontext). 
This allows you to retrieve and manipulate the plugins and result type converters which are installed by ServiceLayer, from within the `Install` and `Uninstall` methods of your plugin.

It's important to note that plugins themselves are very simple to implement, as most of the work is done by the result type converters.

### Example code

#### DocumentServicePlugin
The [DocumentServicePlugin class](https://github.com/davidomid/ServiceLayer/blob/master/ExampleServices/Plugins/DocumentServicePlugin.cs) is a simple example of a plugin. 
This class demonstrates how the `Install` and `Uninstall` methods can be implemented to install a simple result type converter.

#### AspNetCorePlugin
An example of an actual plugin is the [AspNetCorePlugin class](https://github.com/davidomid/ServiceLayer/blob/master/ServiceLayer.Core/AspNetCorePlugin.cs) which is included in ServiceLayer.Core and provides support for easily integrating ServiceLayer with ASP.NET Core applications. 

## Writing custom result type converters
A lot of the work ServiceLayer does revolves around result type converters. These essentially dictate how conversions should be done from result types to other result types. 
Result type converters can be installed and uninstalled by creating a `Plugin` subclass and installing the converter in the plugin's `Install` method.
It's recommended that you fully uninstall result type converters within the `Uninstall` method of your plugin, to prevent any unexpected behaviour.