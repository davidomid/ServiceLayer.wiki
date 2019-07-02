## IPluginCollection

This interface provides access to a list of ServiceLayer plugins which are already installed. It also provides methods for installing and uninstalling any other plugins.

A static instance of this collection is available to you via the `ServiceLayerConfig` class. You can also access it directly from a `Plugin` instance, via the `IPluginContext` property.


### Properties
| Name         | Type              | Description                                                                                                       |
|--------------|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Installed    | IReadOnlyCollection\<Plugin\> | A collection of plugins which are already installed.

### Methods

You can install plugins using the `Install` method:
```csharp
void Install(Plugin plugin);
```

You can uninstall plugins using the `Uninstall method`:
```csharp
void Uninstall(Plugin plugin);
```

