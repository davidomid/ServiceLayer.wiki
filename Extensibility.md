## Writing custom plugins
ServiceLayer can be extended by subclassing the [Plugin class](https://github.com/davidomid/ServiceLayer/wiki/Types#plugin). You can then write your own custom installation and optional uninstallation logic for your plugin.

Plugin classes have access to the `Context` property, which is of type [IPluginContext](https://github.com/davidomid/ServiceLayer/wiki/Types#iplugincontext). 
This allows you to retrieve and manipulate the plugins and result type converters which are installed by ServiceLayer, from within the installation and uninstallation logic of your custom plugins.

### Example code

An example of a plugin is the [AspNetCorePlugin class](https://github.com/davidomid/ServiceLayer/blob/master/ServiceLayer.Core/AspNetCorePlugin.cs) which is included in ServiceLayer.Core and provides support for easily integrating ServiceLayer with ASP.NET Core applications. 

<script src="http://gist-it.appspot.com/https://github.com/davidomid/ServiceLayer/blob/master/ServiceLayer.Core/AspNetCorePlugin.cs"></script>

## Writing custom result type converters
A lot of the work ServiceLayer does revolves around result type converters. These essentially dictate how conversions should be done from result types to other result types. 
Result type converters can be installed and uninstalled by creating a `Plugin` subclass and installing the converter in the plugin's `Install` method.
It's recommended that you fully uninstall result type converters within the `Uninstall` method of your plugin, to prevent any unexpected behaviour.