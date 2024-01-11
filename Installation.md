## Startup

To get started with Rhythm Drop you will be the following;

 - .net 8 web project
 - Install the Rhythm.Drop NuGet package

Once installed add the following to your Program.cs during the `WebApplicationBuilder` before `Build()` is called.

```csharp
builder.AddRhythmDrop();
```

Alternatively if you are using Startup.cs `ConfigureServices(IServiceCollection services)` add the following:

```csharp
public void ConfigureServices(IServiceCollection services) {
    services.AddRhythmDrop();
}
```

## Custom startup

For modifications there is an overload which supports a `IRhythmDropBuilder` for configuring web and infrastructure dependencies. This is a hands off approach so it is recommended you call `AddInfrastructure()` and `AddWeb()` if this is the base project so that other dependencies are registered. Then override your functionality afterwards.

```csharp
builder
    .AddRhythmDrop((dropBuilder) =>
    {
      /*
       * boilerplate dependencies (only needs to be called the first time AddRhythmDrop(configure) is called).
       * if AddRhythmDrop() was previously called this will not be needed.
       */
        dropBuilder.AddInfrastructure();
        dropBuilder.AddWeb();

        dropBuilder.SetComponentMetaDataFactory<MyCustomComponentMetaDataFactory>();
    });
```

This overload is also supported by the `IServiceCollection` implementation too.

## Tag Helpers

Rhythm.Drop (via Rhythm.Drop.Web) comes with a collection of Tag Helpers. Register them in your application's _ViewImports.cshtml file:

```razor
@addTagHelper *, Rhythm.Drop.Web
```