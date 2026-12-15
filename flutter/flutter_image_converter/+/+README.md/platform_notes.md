The package is Flutter-only because its API exposes `dart:ui` and Flutter widget types. It has no pure-Dart entrypoint.

Encoded format detection is delegated to the `image` package and Flutter image codecs. The supported input formats therefore depend on those decoders. SVG and `IconData` are not supported conversion inputs.

Important contracts:

- Byte-input conversions expect encoded image bytes. `image.Image.uint8List` and `image.Image.uint8ListSync` expose the `image` package's internal storage format, not PNG or BMP file bytes.
- `Uint8List` implements `List<int>`, but extension resolution is static. A `Uint8List` referenced through a `List<int>` variable uses the `List<int>` extension route.
- Encoded input bytes are normalized to PNG when required before Flutter codec decoding. Non-PNG input can therefore cost an additional decode and encode round trip.
- Asynchronous conversion does not imply background-isolate execution. Encoding or decoding large images can block the UI isolate and increase memory consumption.
- Decoder detection, decoding, and encoding failures can throw. Undetectable or undecodable input bytes throw `FormatException`. `ImageProvider` failures complete the conversion future as an error, but the current API provides no timeout or cancellation control; use application-level error handling and timeouts for remote or user-controlled sources.
- A `ui.Image` is a native-backed resource. Dispose images you own when they are no longer needed; do not dispose an image still used by a widget, painter, or cache.
