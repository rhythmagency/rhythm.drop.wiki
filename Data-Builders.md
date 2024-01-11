Rhythm Drops comes with a collection of fluent data builders. These provide common data building tasks which can also be extended for specific use cases.

The use of these data builders is completely optional and not required for rendering [common models](/rhythmagency/rhythm.drop/wiki/Common-Models) using [Tag Helpers](/rhythmagency/rhythm.drop/wiki/Tag-Helpers).

Each builder can be injected by a factory to create a new builder instance.

## Images

**Factory:** `IImageBuilderFactory`

**An image with dimensions**
```csharp
var image = _imageBuilderFactory
    .Create()
    .WithAltText("My Image")
    .AndUrl("/my-image.jpg")
    .AddDimensions(600, 400)
    .Build();
```

**An image with sources**
```csharp
List<IImageSource> imageSources =
[
    new ImageSource("/my-image-xs.jpg", new MinMaxWidthRangeImageSourceMediaQuery(default, 575)),
    new ImageSource("/my-image-s.jpg", new MinMaxWidthRangeImageSourceMediaQuery(576, 767)),
    new ImageSource("/my-image-m.jpg", new MinMaxWidthRangeImageSourceMediaQuery(768, 991)),
    new ImageSource("/my-image-l.jpg", new MinMaxWidthRangeImageSourceMediaQuery(992, default))
];
var image = _imageBuilderFactory
    .Create()
    .WithAltText("My Image")
    .AndUrl("/my-image-fallback.jpg")
    .AddDimensions(600, 400)
    .AddSources(imageSources)
    .Build();
```
