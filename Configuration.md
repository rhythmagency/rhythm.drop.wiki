Rhythm Drop support configuration for some of its functionality.

## Components

This configuration is found under `Rhythm:Drop:Components`. Examples will be providing using JSON but any valid .net Options provider format is valid.

Here is the default configuration. As this is default configuration this config will not be required unless you need to override these values.

```json
{
  "Rhythm": {
    "Drop": {
      "Components": {
        "DefaultTheme": "Default",
        "ViewPathPattern": "~/Views/DropComponents/{Theme}/{ViewName}.cshtml"
      }
    }
  }
}
```

### DefaultTheme

This is the default theme used by the component tag helpers if no value is provided at runtime.

This feature is used by the `IDefaultThemeHelper`. If you have a custom implementation of this feature you may not use this setting.

### ViewPathPattern

This is the pattern used to discover component views paths. This contains some tokens (**Theme** is optional):

 - **Theme**: This token will be replaced by the current theme
 - **ViewName**: This token will be replaced by the current component's view name