## Plugins
ServiceLayer can be extended by subclassing the `Plugin` class. You can then write your own custom installation and optional uninstallation logic for your plugin.
An example of a plugin is ServiceLayer.Core, which provides support for easily integrating ServiceLayer with ASP.NET Core applications. 

## Result Type Converters
A lot of the work ServiceLayer does revolves around result type converters. These essentially dictate how conversions should be done from result types to other result types. 
Result type converters can be installed and uninstalled by creating a `Plugin` subclass and installing the converter in the plugin's `Install` method.
It's recommended that you fully uninstall result type converters within the `Uninstall` method of your plugin, to prevent any unexpected behaviour.