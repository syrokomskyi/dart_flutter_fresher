## Conversion map

[![Conversion map for flutter_image_converter](https://raw.githubusercontent.com/syrokomskyi/flutter_image_converter/master/images/conversion-map.webp)](https://github.com/syrokomskyi/flutter_image_converter/blob/master/images/conversion-map.svg)

The diagram is an orientation aid. The matrix below is the authoritative conversion reference. The editable SVG source is [images/conversion-map.svg](https://github.com/syrokomskyi/flutter_image_converter/blob/master/images/conversion-map.svg).

| Source type | Target type | Asynchronous API | Synchronous API | Notes |
| --- | --- | --- | --- | --- |
| `image.Image` | `image.Image` | none | none | Identity; no conversion member. |
| `image.Image` | `ui.Image` | `uiImage` | none | Flutter codec creation is asynchronous. |
| `image.Image` | `widget.Image` | `widgetImage` | `widgetImageSync` | Sync variant routes through PNG bytes. |
| `image.Image` | `ImageProvider` | `imageProvider` | `imageProviderSync` | Sync variant routes through PNG bytes. |
| `image.Image` | `Uint8List` | `uint8List`, `pngUint8List`, `bmpUint8List` | `uint8ListSync`, `pngUint8ListSync`, `bmpUint8ListSync` | `uint8List` uses the inner `image.Image` storage format; PNG and BMP variants encode bytes. |
| `ui.Image` | `image.Image` | `imageImage` | none | Decodes PNG bytes through the `image` package. |
| `ui.Image` | `ui.Image` | none | none | Identity; no conversion member. |
| `ui.Image` | `widget.Image` | `widgetImage` | none | Routes through PNG bytes. |
| `ui.Image` | `ImageProvider` | `imageProvider` | none | Routes through PNG bytes. |
| `ui.Image` | `Uint8List` | `uint8List`, `pngUint8List`, `bmpUint8List` | none | `uint8List` and `pngUint8List` are PNG-encoded bytes; BMP re-encodes. |
| `widget.Image` | `image.Image` | `imageImage` | none | Reads the widget's image provider. |
| `widget.Image` | `ui.Image` | `uiImage` | none | Reads the widget's image provider. |
| `widget.Image` | `widget.Image` | none | none | Identity; no conversion member. |
| `widget.Image` | `ImageProvider` | none | `imageProvider` | Synchronous because the widget already carries its provider. |
| `widget.Image` | `Uint8List` | `uint8List`, `pngUint8List`, `bmpUint8List` | none | PNG is the default byte representation. |
| `ImageProvider` | `image.Image` | `imageImage` | none | Resolves the provider and decodes PNG bytes. |
| `ImageProvider` | `ui.Image` | `uiImage` | none | Resolves the provider through Flutter's image pipeline. |
| `ImageProvider` | `widget.Image` | `widgetImage` | `widgetImageSync` | Both variants construct a widget around the provider. |
| `ImageProvider` | `ImageProvider` | none | none | Identity; no conversion member. |
| `ImageProvider` | `Uint8List` | `uint8List`, `pngUint8List`, `bmpUint8List` | none | PNG is the default byte representation. |
| `Uint8List` | `image.Image` | `imageImage` | `imageImageSync` | Uses the decoder detected by the `image` package. |
| `Uint8List` | `ui.Image` | `uiImage` | none | Uses Flutter's asynchronous image codec. |
| `Uint8List` | `widget.Image` | `widgetImage` | `widgetImageSync` | Sync variant uses `MemoryImage`. |
| `Uint8List` | `ImageProvider` | `imageProvider` | `imageProviderSync` | Produces `MemoryImage` with PNG bytes. |
| `Uint8List` | `Uint8List` | `pngUint8List`, `bmpUint8List` | `pngUint8ListSync`, `bmpUint8ListSync` | Identity for existing bytes; PNG and BMP variants convert the encoded format when needed. |
| `List<int>` | `image.Image` | `imageImage` | `imageImageSync` | Materializes `Uint8List` before decoding. |
| `List<int>` | `ui.Image` | `uiImage` | none | Uses Flutter's asynchronous image codec after materializing bytes. |
| `List<int>` | `widget.Image` | `widgetImage` | `widgetImageSync` | Sync variant materializes bytes and uses `MemoryImage`. |
| `List<int>` | `ImageProvider` | `imageProvider` | `imageProviderSync` | Produces `MemoryImage` with PNG bytes. |
| `List<int>` | `Uint8List` | `uint8List`, `pngUint8List`, `bmpUint8List` | `uint8ListSync`, `pngUint8ListSync`, `bmpUint8ListSync` | `uint8List` materializes raw bytes; PNG and BMP variants convert the encoded format when needed. |

PNG byte-buffer helpers are also exposed: `pngByteData` on `ui.Image`, `widget.Image`, and `ImageProvider`; `pngByteBuffer` on `ui.Image`. They are asynchronous PNG representation accessors rather than independent image-type conversions.

`Uint8List` implements `List<int>`, so byte-oriented results can be consumed through either type. The distinction matters on input: a plain `List<int>` is first materialized as `Uint8List`, while `Uint8List` input is used directly.
