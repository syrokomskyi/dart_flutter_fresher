The package is Flutter-only because its API exposes `dart:ui` and Flutter widget types. It has no pure-Dart entrypoint.

Encoded format detection is delegated to the `image` package and Flutter image codecs. The supported encoded input formats therefore depend on those decoders. SVG is vector markup rather than an encoded bitmap and is intentionally outside the package boundary; parse and rasterize it with `flutter_svg` or `vector_graphics` before converting the resulting bitmap here.

Important contracts:

- Byte-input conversions expect encoded image bytes. `asRawRgbaImage(width: ..., height: ...)` is the explicit escape hatch for uncompressed red-green-blue-alpha pixel bytes and validates the exact length.
- `RawRgbaImage` means tightly packed row-major 8-bit RGBA pixels with no row padding. Its constructor copies input, and its public `bytes` getter returns a copy.
- `image.Image.uint8List` and `image.Image.uint8ListSync` expose the `image` package's internal storage format, not PNG or BMP file bytes and not the portable `RawRgbaImage` contract. Prefer `rawRgbaImage` when pixel bytes cross an API boundary.
- `IconData` conversion rasterizes a font glyph. It does not use an ambient `IconTheme`, `Directionality`, text scaler, opacity, or brightness because no widget context is available.
- `Uint8List` implements `List<int>`, but extension resolution is static. A `Uint8List` referenced through a `List<int>` variable uses the `List<int>` extension route.
- Encoded input bytes are normalized to PNG when required before Flutter codec decoding. Non-PNG input can therefore cost an additional decode and encode round trip.
- Asynchronous conversion does not imply background-isolate execution. Encoding, decoding, rasterizing, or copying large images can block the UI isolate and increase memory consumption.
- Decoder detection, decoding, and encoding failures can throw. Undetectable or undecodable input bytes throw `FormatException`; invalid raw dimensions or byte lengths throw `ArgumentError`. `ImageProvider` failures complete the conversion future as an error, but the current API provides no timeout or cancellation control; use application-level error handling and timeouts for remote or user-controlled sources.
- A `ui.Image` is a native-backed resource. Dispose images you own when they are no longer needed; do not dispose an image still used by a widget, painter, or cache.
