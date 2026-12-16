The package is pure Dart and does not import Flutter. Color, rectangle, size, and point types are re-exported from `pure_dart_ui`.

Parsing is synchronous for embedded tilesets. External tilesets require consumer-provided I/O through `TsxProvider`; the static `TsxProvider.parse` method is only a placeholder, not an implementation.

The parser preserves Tiled data in mutable model objects rather than exposing an immutable canonical schema. Malformed required fields and malformed scalar values fail during parsing; unsupported consumer-specific normalization is outside the package scope.

Tile-layer data supports CSV and base64 encodings; base64 data may be uncompressed, zlib-compressed, or gzip-compressed. Zstandard compression is explicitly unsupported.

Rendering, image decoding, asset bundling, and game-loop integration are deliberately out of scope.
