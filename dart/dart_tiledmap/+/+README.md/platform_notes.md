The core package is pure Dart and does not import Flutter or `dart:io`. Color, rectangle, size, and point types are re-exported from `pure_dart_ui`. The optional `dart_tiledmap_io.dart` entrypoint is the file-system adapter for Dart VM applications.

Parsing is synchronous for embedded tilesets. External tilesets require explicit I/O through `TsxProvider`; the static `TsxProvider.parse` method is retained only for source compatibility and throws an `UnsupportedError` that points to the explicit provider options.

The parser preserves Tiled data in mutable model objects rather than exposing an immutable canonical schema. Malformed required fields and malformed scalar values fail during parsing; unsupported consumer-specific normalization is outside the package scope.

Tile-layer data supports CSV and base64 encodings; base64 data may be uncompressed, zlib-compressed, gzip-compressed, or zstd-compressed.

Rendering, image decoding, asset bundling beyond the explicit VM adapter, and game-loop integration are deliberately out of scope.
