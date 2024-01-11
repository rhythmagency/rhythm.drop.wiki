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

## Links

**Factory:** `ILinkBuilderFactory`

**An anchor link**
```csharp
var link = _linkBuilderFactory
    .Create()
    .WithLabel("Click Here")
    .AndUrl("/my-link")
    .Build();
```

**An anchor with additional attributes**
```
var link = _linkBuilderFactory
    .Create()
    .WithLabel("Click Here")
    .AndUrl("https://some.other/link")
    .IncludeAttribute("target", "_blank")
    .IncludeAttribute("rel", "noopener")
    .Build();
```

**A modal link**
```
IModal modal = CreateModalContent();

var link = _linkBuilderFactory
    .Create()
    .WithLabel("Click Here")
    .AndModal(modal)
    .Build();
```

**A modal link with attributes**
```
IModal modal = CreateModalContent();

var link = _linkBuilderFactory
    .Create()
    .WithLabel("Click Here")
    .AndModal(modal)
// This is an attribute of the link not the modal. Modal attributes are assigned separately during IModal creation.
    .IncludeAttribute("data-link-type", "modal")
    .Build();
```



