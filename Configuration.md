Rhythm Drop supports configuration for some of its functionality.

## Rendering

This configuration is found under `Rhythm:Drop:Rendering`. Examples will be providing using JSON but any valid .net Options provider format is valid.

Here is the default configuration. As this is default configuration this config will not be required unless you need to override these values.

```json
{
    "Rhythm": {
        "Drop": {
            "Rendering": {
                "DefaultTheme": "Default",
                "ViewPathPattern": "~/Views/Drop/{Theme}/{ItemType}/{ViewName}.cshtml",
                "ItemTypes": {
                    "Components": "Components",
                    "Elements": "Elements",
                    "Modals": "Modals"
                }
            }
        }
    }
}
```

### DefaultTheme

This is the default theme used by tag helpers if no value is provided at runtime.

This feature is used by the `IDefaultThemeHelper`. If you have a custom implementation of this feature you may not use this setting.

### ViewPathPattern

This is the pattern used to discover views paths for renderable items (e.g. Components, Elements or Modals). This contains some tokens (**ItemType** and **Theme** are optional):

 - **Theme**: This token will be replaced by the current theme
 - **ItemType**: This token will be replaced by the current item type (e.g. Component, Element or Modal). The output value is determined by the ItemTypes configuration.
 - **ViewName**: This token will be replaced by the current item's view name

### ItemTypes

These are values used by the `{ItemType}` replacement token.