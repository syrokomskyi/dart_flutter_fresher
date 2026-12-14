## Conversion map

[![Conversion map for flutter_image_converter](https://raw.githubusercontent.com/syrokomskyi/flutter_image_converter/master/images/conversion-map.webp)](https://github.com/syrokomskyi/flutter_image_converter/blob/master/images/conversion-map.svg)

The diagram is an orientation aid. The compact matrix is the direction-level reference; the [full conversion reference](https://github.com/syrokomskyi/flutter_image_converter/blob/master/docs/conversions.md) is the member-level authority. The editable SVG source is [images/conversion-map.svg](https://github.com/syrokomskyi/flutter_image_converter/blob/master/images/conversion-map.svg).

| From / To | `image.Image` | `ui.Image` | `widget.Image` | `ImageProvider` | encoded bytes |
| --- | --- | --- | --- | --- | --- |
| `image.Image` | — | A | A/S | A/S | A/S |
| `ui.Image` | A | — | A | A | A |
| `widget.Image` | A | A | — | S | A |
| `ImageProvider` | A | A | A/S | — | A |
| `Uint8List` | A/S | A | A/S | A/S | A/S |
| `List<int>` | A/S | A | A/S | A/S | A/S |

`A` means an asynchronous conversion member exists; `S` means a synchronous conversion member exists; `—` means identity or no conversion member. In the `widget.Image` row, `imageProvider` is synchronous because the widget already carries its provider.

`Encoded bytes` means PNG or BMP file bytes produced by `pngUint8List` or `bmpUint8List`; it does not mean raw pixel buffers. Byte-input rows assume encoded image bytes.
