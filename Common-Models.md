## Components

`IComponent` could be anything from widgets, the page header or page footer.

The intention is they act as a common entry point for blocks of content to be mapped to a view.

Used by the following tag helpers:
* [drop-components](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-components)
* [drop-component](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-component)

## Images

`IImage` represents a single image. This image can have a sourceset, url and alt text.

Building an `IImage` can be done manually or using the `IImageBuilderFactory`.

Used by the following tag helpers:
* [drop-image](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-image)
* [drop-picture](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-picture)
  * [drop-picture-image](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-picture-image)

## Links

`ILink` represents an interactive element on the page. This could be an anchor tag or `IModalLink` which supports `IModal` content.

Building an `ILink` can be done manually or using the `ILinkBuilderFactory`.

Used by the following tag helpers:
* [drop-link](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-link)

## Modals

`IModal` represents pop up content. It can be included as a part of a `IModalLink` or a standalone modal which is displayed by frontend code.

Used by the following tag helpers:
* [drop-modals](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-modals)
* [drop-modal](/rhythmagency/rhythm.drop/wiki/Tag-Helpers#drop-modal)